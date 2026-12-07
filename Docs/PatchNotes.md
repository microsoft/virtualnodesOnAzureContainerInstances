# Summary of what was changed in each new release

## Chart Versions:
### 1.3509.26120401
- Ingesting security patches and dependency updates 🔐
- Updated Kubelet, ProxyCri and Admission Controller to .NET 10 ⬆️

### 1.3509.26111901
- Ingesting security patches and dependency updates 🔐

### 1.3509.26111001
- Ingesting security patches and dependency updates 🔐

### 1.3509.26103003
- Pods can now be assigned multiple managed identities by separating resource IDs with a semicolon in the `microsoft.containerinstance.virtualnode.identity` annotation 🪪
- Addressed an issue we introduced in 1.3509.26102203 where some virtual node workloads could be unexpectedly restarted after certain node maintenance events.🐛
- Improved handling of in-place pod resize requests, which are not yet supported on virtual nodes 📏
- Refined our admission webhooks so they apply only where needed, reducing unintended impact on other pods in the cluster 🎯
- Ingesting security patches and dependency updates 🔐

### 1.3509.26102203
- Updated to 1.35.9 upstream K8s binaries ☸️
- Fixed a potential kubelet crash-loop and repeated resize retries after virtual node infrastructure pod restarts on Kubernetes 1.35 🐛
- Kube-proxy now uses a dedicated service account instead of the virtual node infrastructure identity 🪪
- Ingesting security patches and dependency updates 🔐

### 1.3508.26100701
- Kube-proxy is now supported on confidential containers, as an opt-in via the `microsoft.containerinstance.virtualnode.injectkubeproxy: "true"` annotation 🔒
- The virtual node infrastructure service account now runs with least-privilege RBAC instead of cluster-admin 🪪
- Ingesting security patches and dependency updates 🔐

### 1.3508.26100201
- Enforce same-namespace parent resolution for proxyCri podlets, preventing cross-namespace access 🛡️
- Optimized Azure File share re-staging performance ⏱️
- Ingesting security patches and dependency updates 🔐

### 1.3508.26092102
- Fix for Azure File share volumes being re-staged even without changes on AKS 1.35 🗃️
- Fix for a potential race condition when recreating pods using managed identities 🪪
- Ingesting security patches and dependency updates 🔐

### 1.3508.26091601
- Updated to 1.35.8 upstream K8s binaries ☸️
- Ingesting security patches and dependency updates 🔐

### 1.3507.26090301
- Updated to 1.35.7 upstream K8s binaries ☸️
- Enabled [Azure File Share mounting with MI authentication](/Docs/StorageOptions.md#azure-file-w-mi-auth) on confidential containers 🔒
- The admission controller now runs under its own dedicated service account with least-privilege RBAC instead of sharing the cluster-admin bound virtual node service account 🛡️
- Ingesting security patches and dependency updates 🔐

### 1.3410.26082101
- Improved pod provisioning times on the virtual node ⏱️
- Ingesting security patches and dependency updates 🔐

### 1.3410.26081102
- Ingesting security patches and dependency updates 🔐

### 1.3409.26080501
- Fix for [Azure File Share mounting with MI authentication](/Docs/StorageOptions.md#azure-file-w-mi-auth) 🪪
- Ingesting security patches and dependency updates 🔐

### 1.3409.26073001
- Ingesting security patches and dependency updates 🔐
- Bug fix for potential race condition for recreating init containers that was found to occur rarely during server maintenance events 🩺
  
### 1.3408.26072301
- Ingesting security patches and dependency updates 🔐

### 1.3408.26071502
- Ingesting security patches and dependency updates 🔐

### 1.3408.26070201
- Ingesting security patches and dependency updates 🔐

### 1.3406.26062601
- Ingesting security patches and dependency updates 🔐

### 1.3406.26062301
- Pods are now pinned to Linux AKS nodes and prevented from being scheduled onto other virtual-kubelet nodes via AKS-required affinity rules 📌
- Ingesting security patches and dependency updates 🔐

### 1.3406.26061201
- Ingesting security patches and dependency updates 🔐

### 1.3406.26060501
- Added support for VerticalPodAutoscaler (VPA) on VN2 pods (`Off`, `Initial`, and `Recreate` modes) 📐
- Ingesting security patches and dependency updates 🔐

### 1.3406.26051402
- Reduced resource (CPU/memory) requests and limits for VN2 infrastructure containers to optimize footprint while remaining reliable at scale 📉
- Ingesting security patches and dependency updates 🔐

### 1.3406.26050602
- Increased coverage of auto-recovery, health checks, and added topology spread for virtual node infrastructure on AKS 🩺
- Auto-recovers node on errors registering virtual CSI node driver 🔁
- Security patches and dependency updates 🔐

### 1.3406.26050102
- Added support for [Workload Identity for VN2 infrastructure pods](/Docs/NodeCustomizations.md#workload-identity-for-infrastructure-pods) 🪪
- Improved namespace handling — Helm `--namespace` flag is now respected across all resources 📛
- All VN2 containers are now FIPS compliant 🔒
- Ingesting security patches and dependency updates 🔐

### 1.3406.26042204
- Added support for [FIPS compliant AKS](https://learn.microsoft.com/en-us/azure/aks/enable-fips-nodes) 🤐
- Ingested security patches and dependency updates 🔐

### 1.3406.26040703
- Updated to 1.34.6 upstream K8s binaries ☸️
- Fix for edge case that could cause infra pod restores to get stuck 🪤
- Ingesting security patches and dependency updates 🔐

### 1.3307.26033004
- Resolved compatibility issue with AKS 1.34 👩🏿‍💻
- Fixed potential race condition that can occur while recreating pods that are running as a Managed Identity 🪪
- Ingesting security patches and dependency updates 🔐

### 1.3307.26030202
- Allow customers to increase resource allocation to kubeProxy if desired 🐿️
- Reduced ImageCaching logs to only contain image names / tags of images instead of enumerating all properties 🖼️
- Ingesting security patches and dependency updates 🔐

### 1.3307.26011601
- Fix for scenario where virtual node could continue to track deleted container groups 👻
- Ingesting security patches and dependency updates 🔐

### 1.3305.25112102
- Added capability to use [Az File Mounts w/ MI auth](/Docs/StorageOptions.md#azure-file-w-mi-auth) instead of client secret auth 👑
- Fix for resource allocation for pods using K8s Sidecars 🐿️

### 1.3305.25111802
- Adding a configuration option to [disable kube-proxy at the node level](/Docs/NodeCustomizations.md#disabling-the-kube-proxy), default is no change from existing behaviors. 🚫
- Ingesting security patches and dependency updates 🔐

### 1.3305.25102301
- Update K8s Binaries to 1.33.05 🎊
  - **IMPORTANT NOTE:** This update has no regressions when used with AKS 1.32 or 1.33. Please upgrade to this HELM before updating your AKS to 1.33. [More details on compatibility as well as versioning are being documented here!](/Docs/VersionCompatibility.md)
- Added capability to [pull images from ACR set to use private network settings](/Docs/NodeCustomizations.md#using-a-private-acr-with-trusted-access) ⛔
- Added new metric endpoint which [can be used with Prometheus / Grafana](/Docs/ContainerMetrics.md#utilizing-new-metrics-endpoint-w-prometheus--grafana) 🔥
- Ingesting security patches and dependency updates 🔐

### 1.3208.25100802
- Fixed potential long wait on file monitor lock 🔐
- Updated handling of some non-impactful errors to no longer bubble to Kubelet 👌🏿
- Removed some verbose logs that can cause performance issues under heavy load 🔃
- Added additional local log scrubbing for some Az File mount scenarios 🧼
- Cleaned up an unused HELM value 🪖

### 1.3208.25092503
- Update to add capability of setting custom ARM tags for generated ACI CGs 🆕

### 1.3208.25082901
- Update K8s Binaries to 1.32.08 🎊
  - **IMPORTANT NOTE:** Previous 1.30.* virtual nodes releases have no regressions being used with 1.30, 1.31, and 1.32 AKS... **but** 1.32.* virtual nodes requires being run on 1.32.* AKS for full functionality. Please update your AKS cluster to 1.32.* before upgrading your virtual node helm install to this version! [More details on compatibility as well as versioning are being documented here!](/Docs/VersionCompatibility.md)
- Scrubbing secrets that were previously being locally logged 🧼
- Fix for /stats/summary API from Kubelet 🗽
- Added ARM endpoint override to allow virtual nodes to be used in non-public Azure clouds 🤐
- Ingesting security patches and dependency updates 🔐

### 1.3012.25080101
- Update to use new file / mount propagation sidecar 🚃
- Ingesting security patches 🔐

### 1.3012.25072501
- Fix for issue rotating credentials for kube-proxy 🐛
- Customization option added to allow customers with niche requirements to hostPath mount container log directory for virtual node infrastructure pods 🛃

### 1.3012.25071301
- Ingesting security patches 🔐

### 1.3012.25061701
- Fix for a potential race condition when rotating log files 🐛
- Fix for potential issue where automated recovery code for PLEG Health issues could cause boot cycling of infra pods 🦟
- New Health check added to ensure in rare conditions where infra pods running on AKS lose networking they are detected and restarted 🛜
- Misc Vulnerability patches applied to infrastructure pods 🔐

### 1.3012.25060201
- Add option for configuring Pod Disruption Budget resources for the HELM deployed virtual node infra pods 🆕
- Add option for specifying Priority Class names for the HELM deployed virtual node infra pods ☸️

### 1.3012.25050901
- Updating HELM to use configured images.pullSecrets when creating AdmissionController, for parity in a niche scenario 🦜

### 1.3012.25042501
- Enabled the ability to encrypt deployment data in ACI via Customer Managed Keys for on-demand pods (not yet supported for standby pools) 🔑
- Removed local logging which captured an already invalidated credential token, to avoid the false positives on logged credentials 🐛
- Updated packaged K8s binaries to the latest upstream builds for relevant K8s minor versions ⬆️
- Updated dependencies to address vulnerability reports 🆙

### 1.3009.25031902
- Updated Admission Controller to be built / run on more modern .NET 🥅
- Bug fix for potential deadlock of CRI cache state when many pod deletions occur at once 🐛
- Minor bug fix for logs from virtual node infra missing some relevant data 🐛
- Minor HELM fix to clean up warnings ☸️

### 1.3009.25031001
- Updated virtual node's with compatibility with 1.30, updating to use upstream binaries from 1.30.09 🐣
  - While 1.30 has breaking changes for K8s internal implementation compared to 1.29, this virtual node update ships with both 1.29 and 1.30 binaries and will conditionally use those compatible with the AKS node version it is deployed to.
  - Since virtual nodes is compatible on both sides of that breaking change boundary, existing customers should update their virtual nodes deployment to this 1.30.* compatible deployment FIRST, and then allow their AKS up update node images to 1.30.*
- Added capability to specify a default Azure Zone to deploy pods to at the VN2 level. This is in addition to the existing capability for specifying the zone for particular pods... and the pod having an explicit zone specification will take precedence over the virtual node's node configuration. See further details in the pod and node configuration sections 📝

### 1.2912.25013001
- Bug fix for rare issue that if hit could prevent a virtual node infra pod from successfully initializing 🐛
- Provided ability for customer to configure the usage of a different Azure Resource Group to put ACI CGs into to back virtual node pods. This will enable usage of virtual node with AKS's new NRG lockdown feature. 🆕
- Added annotations to virtual node infra pods to enable them to keep functioning when used with an AKS configured for its customer containers to use an http proxy. 🗒️
- Added ability to use Standby Pool functionality, now in Public Preview! For more information, [see here](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-overview) 🎱

### 1.2912.25010701
- Updated virtual node's upstream binaries to 1.29.12 🐣
- Updated Chart Versioning to match (K8sMajor).(K8sMinor)(K8sPatch).(virtualnodeBuildDate)(virtualnodeBuildNumber) 📰
  - Resolves an issue with web publishing of HELM... HELM isn't fully supportive of SEMVER standards, so removing the `+`
  - Preserves ability for matching virtual nodes' K8s version with AKS control plane
- Updated build processes / dependencies for virtual node's infra containers to resolve security advisories 🔐

### 1.2908.24110801
- Updated virtual node's Kubelet to upstream K8s' 1.29.8 🐣
  - When run with AKS 1.29.*, now enables new 1.29 functionalities for K8s! EG - new K8s style sidecars, now running on virtual nodes!
- Updated Chart Versioning to match K8sVersion+BuildDate.BuildNumber 📰
  - This should enable customers to take updates while also keeping within version compatibility of their AKS's K8s version. 
- Enable VNET override at virtual node level 🛜
  - If `aciSubnetName` provided to `values.yaml` is a full resource ID, it will be used as-is as the default subnet (instead of defaulting to the AKS VNET and looking for the value as a subnet name within it). This allows overriding the default behavior for the whole node.
- Configure Kubelet to auto-rotate certificates ♻️
  - Today, virtual nodes have a node certificate generated for them to access the K8s control plane, which expires in 100 days. With this updated configuration, the kubelet will auto-rotate that certificate when it is in the 10-30% lifetime remaining range. 
