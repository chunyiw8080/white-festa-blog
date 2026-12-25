---
title: "[AI-homelab] 为 Kubernetes 集群配置 NVIDIA GPU 支持"
published: 2026-12-23
pinned: true
description: "将 KVM 宿主机作为 GPU 节点加入 Kubernetes 集群，使用 NVIDIA Container Toolkit 为 containerd 配置 NVIDIA 运行时，通过 NVIDIA Device Plugin 注册 GPU 资源，并结合 RuntimeClass 在 Pod 中按需使用宿主机的 GPU。"
tags: [AI-infra,nvidia,Kubernetes]
category: 容器
draft: false
---

# 集群架构

这里用一台物理机跑了3台KVM虚拟机，物理机本身也加入了集群。只有物理机上有一张RTX 5060 Ti，由于i5-14400F CPU没有核显，如果将显卡直通给虚拟机会导致物理机无法使用GUI，因此显卡没有直通给虚拟机。

```mermaid
flowchart TB
    subgraph metal["物理机 kubuntu（metal）"]
        dp["NVIDIA Device Plugin"] -->|"注册 1 张 RTX 5060 Ti"| kubelet["kubelet"]
        kubelet --> lb["HAProxy<br/>192.168.122.1:6443"]
    end
    infra["k8s-infra-1<br/>KVM · infra"] -->|kubelet| lb
    worker["k8s-worker-1<br/>KVM · worker"] -->|kubelet| lb
    lb --> cp["k8s-cp-1（KVM · control-plane）<br/>kube-apiserver<br/>192.168.122.11:6443"]
```

集群使用Calico，kube-proxy使用nftables模式。下面为各节点的角色和自定义标签。

| Node Name | Role | Label |
| --- | --- | --- |
| `k8s-cp-1` | `control-plane` | — |
| `k8s-infra-1` | `infra` | `node-role/kubernetes.io=infra`、`logging=""`、`monitor=""` |
| `k8s-worker-1` | `worker` | `node-role/kubernetes.io=worker`、`worker=""` |
| `kubuntu` | `metal` | `node-role/kubernetes.io=metal`、`gpu=true` |

# 安装 NVIDIA Container Toolkit
参考：[Installing the NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#installing-the-nvidia-container-toolkit)
## 1. 安装所需的前置依赖
```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
   ca-certificates \
   curl \
   gnupg2
```

## 2. 安装nvidia官方仓库
```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

## 3. 更新包列表
```bash
sudo apt-get update
```

## 4. 安装NVIDIA Container Toolkit相关的包
```bash
export NVIDIA_CONTAINER_TOOLKIT_VERSION=1.20.3-1
  sudo apt-get install -y \
      nvidia-container-toolkit=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      nvidia-container-toolkit-base=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container-tools=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container1=${NVIDIA_CONTAINER_TOOLKIT_VERSION}
```

# 修改配置文件
## 1. 更新nvidia-container-runtime的日志等级和日志路径（可选）
```bash
sudo nvidia-ctk config --in-place \
    --set nvidia-container-runtime.log-level=debug \
    --set nvidia-container-runtime.debug=/var/log/nvidia-container-runtime.log
```

## 2. 为kubernetes修改配置文件
```bash
sudo nvidia-ctk runtime configure --runtime=containerd
sudo systemctl restart containerd
```
此命令会创建一个`/etc/containerd/conf.d/99-nvidia.toml`的子配置，定义了两个 runtime handler：`runc（默认）`和 `nvidia`。  
具体配置如下：
```toml
version = 3

[plugins]

  [plugins."io.containerd.cri.v1.runtime"]

    [plugins."io.containerd.cri.v1.runtime".containerd]
      default_runtime_name = "runc"

      [plugins."io.containerd.cri.v1.runtime".containerd.runtimes]

        [plugins."io.containerd.cri.v1.runtime".containerd.runtimes.nvidia]
          runtime_type = "io.containerd.runc.v2"

          [plugins."io.containerd.cri.v1.runtime".containerd.runtimes.nvidia.options]
            BinaryName = "/usr/bin/nvidia-container-runtime"
            SystemdCgroup = true

        [plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc]
          runtime_type = "io.containerd.runc.v2"

          [plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc.options]
            SystemdCgroup = true
```
这套配置定义了：
- 默认 runtime = runc： 普通 Pod 走标准 runc，容器里没有 GPU 设备
- 命名 runtime = nvidia： 写 `runtimeClassName: nvidia` 的 Pod 走 nvidia-container-runtime，这里Auto模式下通过CDI注入 GPU

# 配置NVIDIA device plugin for Kubernetes
NVIDIA device plugin for Kubernetes以DaemonSet的形式运行在集群中，此应用有以下能力：
- 展示集群中各节点上的 GPU 数量
- 监控 GPU 的健康状况
- 在 Kubernetes 集群中运行支持 GPU 的容器  

参考：[NVIDIA device plugin for Kubernetes](https://github.com/NVIDIA/k8s-device-plugin)
## 1. 检查驱动和前置要求
1. 检查NVIDIA驱动版本
```bash
nvidia-smi | head -3
```
应有以下结果
```
Wed Dec 23 15:18:55 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.112.07             Driver Version: 595.112.07     CUDA Version: 13.2     |
```
确保 `Driver Version` 对应的驱动支持你的显卡和要运行的CUDA程序，我这里是595.112.07

2. 检查nvidia-container-toolkit 版本 >= 1.7.0
```bash
nvidia-ctk --version
```

## 2. 部署nvidia RuntimeClass
```bash
cat > runtimeclass.yaml << EOF
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: nvidia
handler: nvidia
EOF
```
然后应用
```bash
kubectl apply -f runtimeclass.yaml
```

## 启用 kubernetes集群的GPU支持
1. 获取device plugin daemonset
```bash
wget https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.1/deployments/static/nvidia-device-plugin.yml
```
2. 增加nodeSelector  
使用nodeSelector确保只有GPU节点运行此Pod，在`.spec.template.spec.nodeSelector`下面增加`gpu: "true"`的选择器；如果节点尚无标签，可以执行以下命令增加标签
```bash
kubectl label nodes <node-name> gpu=true
```
3. 指定runtimeClass  
在`.spec.template.spec`下增加`runtimeClassName: nvidia`  
4. 应用配置
```bash
kubectl apply -f nvidia-device-plugin.yml
```
5. 检查Pod  
```bash
kubectl get pods -n kube-system -l name=nvidia-device-plugin-ds -o wide
```

# 部署测试Pod
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod-test
spec:
  restartPolicy: Never
  runtimeClassName: nvidia
  nodeSelector:
    gpu: "true"
  containers:
    - name: cuda-vectoradd
      image: nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda12.5.0
      resources:
        limits:
          nvidia.com/gpu: 1
EOF
```
检查Pod的日志，如果显示如下，就代表配置正常，Pod可以拿到GPU资源
```bash
kubectl logs gpu-pod-test
```
```
Copy input data from the host memory to the CUDA device
CUDA kernel launch with 196 blocks of 256 threads
Copy output data from the CUDA device to the host memory
Test PASSED
Done
```

# 排错（可选）
Pod可能会无法运行，典型的错误提示：
```
failed to create the automatic CDI modifier: failed to generate CDI spec for mode "auto": failed to construct device spec generators: failed to initialize NVML: ERROR_LIBRARY_NOT_FOUND
```
这是Auto模式下nvidia-container-runtime在生成 CDI 设备规格时，找不到 `libnvidia-ml.so.1`。

先看一下报错的Pod跑在哪个节点上。我这里是因为两台没有直通显卡的虚拟机也运行了Device Plugin，增加上面的nodeSelector后就好了，Auto模式下测试Pod也能正常运行。

如果Pod已经跑在GPU节点上，先在这个节点上检查驱动和NVML库。
```bash
nvidia-smi
ldconfig -p | grep -F libnvidia-ml.so.1
```

如果驱动和NVML库都正常，怀疑是CDI的问题，可以临时改为legacy模式排查。legacy模式已弃用，默认保留Auto就好。
```bash
sudo nvidia-ctk config --in-place --set nvidia-container-runtime.mode=legacy
```
legacy 模式下 nvidia-container-runtime 通过 prestart hook 调用 nvidia-container-cli 注入设备，不走 CDI spec 生成。修改后删除这个节点上的Device Plugin Pod，让DaemonSet重新创建。
```bash
kubectl delete pod -n kube-system <Device-Plugin-Pod名称>
```
排查完改回Auto模式，再重建一次这个节点上的Device Plugin Pod。
```bash
sudo nvidia-ctk config --in-place --set nvidia-container-runtime.mode=auto
```
