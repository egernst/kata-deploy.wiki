 podSync:


-- if not killing:

-create a pod container manager:
ContainerManager: cm/container_manager.go
  --> has a PodContainerManager as part of ContainerManager (interface):
  --> implementors of PodContainerManager (ifc defined in cm/types.go): pod_container_manager_linux.go, podContaienrManagerImpl
PodContainerManager: stores and manages pod level containers. Pod works interace wit hthe PodContainermanager to create and destroy containers for the pod. This, AFAICT, is what manages the pod cgroups

podContaienrManagerImpl: It is the general implementation which allows pod level container management
if qos Cgroup is enabled

### if pod is not terminated:


....... if the pod's cgroups don't exist, we should update the QOSCgroups**
  kubelet.go:1613
If creating a pod, call to create cgroups are created [here](https://github.com/kubernetes/kubernetes/blob/c47ab33e670cd5589b07418457e39b25cea6512f/pkg/kubelet/kubelet.go#L1613):
```go
1613     if err := kl.containerManager.UpdateQOSCgroups()
```
   --- interface implemented by container_manager_linux: UpdateQOSCgroups: pkg/kubelet/cm/container_manager_linux.go :

538 func (cm *containerManagerImpl) UpdateQOSCgroups() error {
539         return cm.qosContainerManager.UpdateCgroups()
540 }

qosContainerManager (interface) is impl by qosContainerManagerImpl in cm/qos_container_manager_linux.go

relevant: functions:
```go
169 func (m *qosContainerManagerImpl) setCPUCgroupConfig(configs map[v1.PodQOSClass]*CgroupConfig) error {
170         pods := m.activePods()
171         burstablePodCPURequest := int64(0)
172         for i := range pods {
173                 pod := pods[i]
174                 qosClass := v1qos.GetPodQOS(pod)
175                 if qosClass != v1.PodQOSBurstable {
176                         // we only care about the burstable qos tier
177                         continue
178                 }
179                 req, _ := resource.PodRequestsAndLimits(pod)
180                 if request, found := req[v1.ResourceCPU]; found {
181                         burstablePodCPURequest += request.MilliValue()
182                 }
183         }
184
185         // make sure best effort is always 2 shares
186         bestEffortCPUShares := uint64(MinShares)
187         configs[v1.PodQOSBestEffort].ResourceParameters.CpuShares = &bestEffortCPUShares
188
189         // set burstable shares based on current observe state
190         burstableCPUShares := MilliCPUToShares(burstablePodCPURequest)
191         configs[v1.PodQOSBurstable].ResourceParameters.CpuShares = &burstableCPUShares
192         return nil
193 }
```
