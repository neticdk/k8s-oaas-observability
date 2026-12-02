# aoi

![Version: 0.1.64](https://img.shields.io/badge/Version-0.1.64-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

A Helm chart for Netic application operations infrastructure

**Homepage:** <https://github.com/neticdk/k8s-oaas-observability>

## Installing the Chart

To install the chart with the release name `my-release`:

```bash
$ helm repo add netic-oaas https://neticdk.github.io/k8s-oaas-observability
$ helm install my-release netic-oaas/aoi
```

## Source Code

* <https://github.com/neticdk/k8s-oaas-observability>

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://grafana.github.io/helm-charts | grafana | 8.15.0 |
| https://victoriametrics.github.io/helm-charts/ | victoria-metrics-single-1(victoria-metrics-single) | 0.52.0 |
| https://victoriametrics.github.io/helm-charts/ | victoria-metrics-single-2(victoria-metrics-single) | 0.52.0 |

## Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| alerting.chartVersion | string | `"0.25.2"` |  |
| alerting.clusterId | string | `""` | Value of the label (cluster_id) |
| alerting.clusterWideNamespace.bootstrapConfig | object | `{"externalSecretsStore":{},"git":{"bitbucket":{},"github":{},"gitlab":{}},"vault":{}}` | overwrite options configured in global.bootstrapConfig |
| alerting.clusterWideNamespace.bootstrapConfig.externalSecretsStore | object | `{}` | overwrite externalSecretStore options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| alerting.clusterWideNamespace.bootstrapConfig.git.github | object | `{}` | overwrite git options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| alerting.clusterWideNamespace.bootstrapConfig.vault | object | `{}` | overwrite vault options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| alerting.clusterWideNamespace.enabled | bool | `false` | Create alerting namespace for cluster-wide alert definitions |
| alerting.clusterWideNamespace.name | string | `"application-operations-alerting"` |  |
| alerting.clusterWideNamespace.projectBootstrap | object | `{"git":{}}` | Options to configure the projectBootstrap used for cluster-wide alert namespace. |
| alerting.configMap | string | `"example-alerts"` | Configmap the contains alerting rules |
| alerting.enabled | bool | `false` | Enable deploying alerting components |
| alerting.helmRelease | object | `{"values":{"alertmanager":{"configReloader":{"image":{"pullPolicy":"Always","registry":"ghcr.io","repository":"neticdk/inotifywait-reloader","tag":"v0.0.2"},"resources":{"limits":{"memory":"96Mi"},"requests":{"cpu":"10m","memory":"96Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}},"emailPasswordMount":false,"image":{"registry":"docker.io","repository":"prom/alertmanager","tag":"v0.35.1"},"podSecurityContext":{"enabled":true,"fsGroup":2000,"runAsGroup":3000,"runAsUser":1000},"priorityClassName":"secure-cloud-stack-tenant-namespace-application-critical","resources":{"limits":{"memory":"64Mi"},"requests":{"cpu":"10m","memory":"64Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"enabled":true,"readOnlyRootFilesystem":true}},"server":{"configReloader":{"image":{"pullPolicy":"Always","registry":"docker.io","repository":"kiwigrid/k8s-sidecar","tag":"1.30.11@sha256:91b49e5b6d2fb03e7a9014f8b072d0de199987845b02d96ce458dd9f14e753f5"},"resources":{"limits":{"memory":"96Mi"},"requests":{"cpu":"10m","memory":"96Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}},"image":{"pullPolicy":"Always","registry":"docker.io","repository":"victoriametrics/vmalert"},"podSecurityContext":{"enabled":true,"fsGroup":2000,"runAsGroup":3000,"runAsUser":1000},"priorityClassName":"secure-cloud-stack-tenant-namespace-application-critical","resources":{"limits":{"memory":"64Mi"},"requests":{"cpu":"10m","memory":"64Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true},"service":{"clusterIP":""}}}}` | Values to configure for the victoria-metrics-alert helm chart. https://github.com/VictoriaMetrics/helm-charts/blob/master/charts/victoria-metrics-alert/values.yaml |
| alerting.helmRelease.values.alertmanager.emailPasswordMount | bool | `false` | Boolean that is used to mount the secret aoi-alertmanager-email-password into the alertmanager container |
| alerting.helmRepository | string | `"https://victoriametrics.github.io/helm-charts/"` | Override the default helmRepository used to deploy alerting components |
| alerting.namespaces | list | `[]` | List of namespaces which should have alerting components deployed |
| authProxy.affinity | list | `[]` |  |
| authProxy.annotations | object | `{}` |  |
| authProxy.enabled | bool | `true` | Enable filtering of Prometheus Queries based on client JWT token (Grafana) |
| authProxy.extraArgs | list | `[]` |  |
| authProxy.extraEnv | list | `[]` |  |
| authProxy.extraEnvFrom | list | `[]` |  |
| authProxy.image.registry | string | `"registry.netic.dk"` |  |
| authProxy.image.repository | string | `"netic-oaas/cortex-proxy"` |  |
| authProxy.image.tag | string | `"v1.0.4"` |  |
| authProxy.nodeSelector | object | `{}` |  |
| authProxy.podAnnotations | object | `{}` |  |
| authProxy.podLabels | object | `{}` |  |
| authProxy.podManagementPolicy | string | `"Parallel"` |  |
| authProxy.podSecurityContext.fsGroup | int | `2000` |  |
| authProxy.podSecurityContext.runAsGroup | int | `3000` |  |
| authProxy.podSecurityContext.runAsNonRoot | bool | `true` |  |
| authProxy.podSecurityContext.runAsUser | int | `1000` |  |
| authProxy.priorityClassName | string | `nil` |  |
| authProxy.replicas | int | `1` |  |
| authProxy.resources.limits.memory | string | `"64Mi"` |  |
| authProxy.resources.requests.cpu | string | `"100m"` |  |
| authProxy.resources.requests.memory | string | `"64Mi"` |  |
| authProxy.selectorLabels | object | `{}` |  |
| authProxy.service.annotations | object | `{}` |  |
| authProxy.service.labels | object | `{}` |  |
| authProxy.terminationGracePeriodSeconds | int | `30` |  |
| authProxy.tolerations | list | `[]` |  |
| authProxy.topologySpauthProxyConstraints | list | `[]` |  |
| dashboards.bootstrapConfig | object | `{"externalSecretsStore":{},"git":{"bitbucket":{},"github":{},"gitlab":{}},"vault":{}}` | overwrite options configured in global.bootstrapConfig |
| dashboards.bootstrapConfig.externalSecretsStore | object | `{}` | overwrite externalSecretStore options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| dashboards.bootstrapConfig.git.github | object | `{}` | overwrite git options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| dashboards.bootstrapConfig.vault | object | `{}` | overwrite vault options, make sure to include all options in overwrite, it is not merged with globally defined options. |
| dashboards.projectBootstrap | object | `{"git":{}}` | Options to configure the projectBootstrap used for tenant dashboard namespace |
| externalSecret.vaultDataFromKey | string | `nil` |  |
| externalSecret.vaultMountPath | string | `nil` |  |
| externalSecret.vaultPath | string | `nil` |  |
| externalSecret.vaultServer | string | `nil` |  |
| global.annotations | object | `{}` |  |
| global.bootstrapConfig | object | `{"externalSecretsStore":{},"git":{"bitbucket":{},"flavor":"github","github":{},"gitlab":{}},"vault":{}}` | Options to configure the bootstrapConfig globally can be overwritten for dashboards and clusterWideNamespace alerting namespace. .Values.dashboards.bootstrapConfig .Values.alerting.clusterWideNamespace.bootstrapConfig |
| global.bootstrapConfig.git.flavor | string | `"github"` | Which git flavor to use, currently only supports github, gitlab and bitbucket |
| global.clusterDomain | string | `"cluster.local"` |  |
| global.containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| global.containerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| global.containerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| global.image.pullPolicy | string | `"Always"` |  |
| global.imagePullSecrets | list | `[]` |  |
| global.podAnnotations | object | `{}` |  |
| global.podLabels | object | `{}` |  |
| global.priorityClassName | string | `nil` | Default priorityClassName to use |
| global.revisionHistoryLimit | int | `5` |  |
| global.serviceAnnotations | object | `{}` |  |
| global.serviceLabels | object | `{}` |  |
| global.tsdb.enabled | bool | `true` |  |
| global.tsdb.high_availability.enabled | bool | `false` | Enable high-availability for tsdb (Victoria-metrics-single) |
| grafana.containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| grafana.containerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| grafana.containerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| grafana.enabled | bool | `true` | If true deploy Grafana for tenant dashboards |
| grafana.image.pullPolicy | string | `"Always"` |  |
| grafana.ingress.enabled | bool | `false` |  |
| grafana.ingress.fqdn | string | `nil` |  |
| grafana.podPortName | string | `"http"` |  |
| grafana.priorityClassName | string | `"secure-cloud-stack-tenant-namespace-application-critical"` |  |
| grafana.resources.limits.memory | string | `"256Mi"` |  |
| grafana.resources.requests.cpu | string | `"100m"` |  |
| grafana.resources.requests.memory | string | `"256Mi"` |  |
| grafana.sidecar.dashboards.enabled | bool | `true` |  |
| grafana.sidecar.dashboards.folderAnnotation | string | `"grafana_dashboard_folder"` | override grafana folder using annotation |
| grafana.sidecar.dashboards.label | string | `"application-operations-dashboards"` | Load configmaps with label key |
| grafana.sidecar.dashboards.provider.disableDelete | bool | `true` |  |
| grafana.sidecar.dashboards.provider.foldersFromFilesStructure | bool | `true` |  |
| grafana.sidecar.dashboards.searchNamespace | list | `["application-operations-dashboards"]` | Watch for configmaps in namespaces |
| grafana.sidecar.datasources.enabled | bool | `true` |  |
| grafana.sidecar.datasources.label | string | `"aoi_grafana_datasource"` |  |
| grafana.sidecar.image.registry | string | `"docker.io"` |  |
| grafana.sidecar.image.repository | string | `"kiwigrid/k8s-sidecar"` |  |
| grafana.sidecar.image.tag | string | `"1.30.11@sha256:91b49e5b6d2fb03e7a9014f8b072d0de199987845b02d96ce458dd9f14e753f5"` |  |
| grafana.sidecar.imagePullPolicy | string | `"Always"` |  |
| grafana.sidecar.resources.limits.memory | string | `"96Mi"` |  |
| grafana.sidecar.resources.requests.cpu | string | `"50m"` |  |
| grafana.sidecar.resources.requests.memory | string | `"96Mi"` |  |
| grafana.sidecar.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| grafana.sidecar.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| grafana.sidecar.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| grafana.testFramework.enabled | bool | `false` |  |
| prometheus.configReloader.image.pullPolicy | string | `"Always"` |  |
| prometheus.configReloader.image.registry | string | `"quay.io"` |  |
| prometheus.configReloader.image.repository | string | `"prometheus-operator/prometheus-config-reloader"` |  |
| prometheus.configReloader.image.tag | string | `"v0.82.2@sha256:710458fdccd42d56bb5b20b548fe9a2f832c12aa26256e80cda48a9edb0454ff"` |  |
| prometheus.configReloader.resources.limits.memory | string | `"25Mi"` |  |
| prometheus.configReloader.resources.requests.cpu | string | `"10m"` |  |
| prometheus.configReloader.resources.requests.memory | string | `"25Mi"` |  |
| prometheus.configReloader.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| prometheus.configReloader.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| prometheus.configReloader.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| prometheus.externalLabels | object | `{}` | labels to add to all metrics. externalLabels:   cluster_id: "${cluster_provider}_${cluster_name}"   cluster: ${cluster_name}   cluster_type: "${cluster_type}"   prometheus_cluster: ${cluster_name}/aoi-prometheus   provider: "${cluster_provider}" |
| prometheus.extraVolumeMounts | list | `[]` |  |
| prometheus.extraVolumes | list | `[]` |  |
| prometheus.image.pullPolicy | string | `"Always"` |  |
| prometheus.image.registry | string | `"docker.io"` |  |
| prometheus.image.repository | string | `"victoriametrics/vmagent"` |  |
| prometheus.image.tag | string | `"v1.124.0@sha256:9f0cfd832f28aa1a52618bad201d9363d5b62682f56e08fed0db6356c5104be7"` |  |
| prometheus.persistence.size | string | `"60Gi"` |  |
| prometheus.podAnnotations | object | `{}` |  |
| prometheus.podMonitorNamespaceSelector.matchLabels | object | `{}` |  |
| prometheus.podMonitorSelector.matchLabels | object | `{}` |  |
| prometheus.podSecurityContext.fsGroup | int | `2000` |  |
| prometheus.podSecurityContext.runAsGroup | int | `3000` |  |
| prometheus.podSecurityContext.runAsNonRoot | bool | `true` |  |
| prometheus.podSecurityContext.runAsUser | int | `1000` |  |
| prometheus.priorityClassName | string | `nil` |  |
| prometheus.probeNamespaceSelector.matchLabels | object | `{}` |  |
| prometheus.probeSelector.matchLabels | object | `{}` |  |
| prometheus.relabelConfig | string | `"- source_labels: [cluster_id, namespace]\n  separator: _\n  regex: (.*)\n  target_label: namespace_id\n  replacement: $1\n  action: replace\n"` | relabel configs to apply to samples before ingestion. |
| prometheus.resources.limits.memory | string | `"768Mi"` |  |
| prometheus.resources.requests.cpu | string | `"100m"` |  |
| prometheus.resources.requests.memory | string | `"256Mi"` |  |
| prometheus.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| prometheus.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| prometheus.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| prometheus.securityContext.runAsGroup | int | `3000` |  |
| prometheus.securityContext.runAsNonRoot | bool | `true` |  |
| prometheus.securityContext.runAsUser | int | `1000` |  |
| prometheus.serviceMonitor.extraLabels."netic.dk/monitoring" | string | `"true"` |  |
| prometheus.serviceMonitor.interval | string | `"60s"` |  |
| prometheus.serviceMonitor.selfMonitor | bool | `true` |  |
| prometheus.serviceMonitorNamespaceSelector | object | `{"matchLabels":{}}` | selectors for serviceMonitor, podMonitor and probe Default is to match all objects |
| prometheus.serviceMonitorSelector.matchLabels | object | `{}` |  |
| promxy.affinity | list | `[]` |  |
| promxy.annotations | object | `{}` |  |
| promxy.config | string | `"##\n### Promxy configuration\n##\npromxy:\n  server_groups:\n    - static_configs:\n        - targets:\n          - victoria-metrics-single-1-server.{{ .Release.Namespace }}.svc.{{ .Values.global.clusterDomain }}:8428\n      labels:\n        replica: 1\n      http_client:\n        dial_timeout: 1s\n      ignore_error: true\n      remote_read: true\n      remote_read_path: /api/v1\n    - static_configs:\n        - targets:\n          - victoria-metrics-single-2-server.{{ .Release.Namespace }}.svc.{{ .Values.global.clusterDomain }}:8428\n      labels:\n        replica: 2\n      http_client:\n        dial_timeout: 1s\n      ignore_error: true\n      remote_read: true\n      remote_read_path: /api/v1\n"` |  |
| promxy.extraArgs | list | `[]` |  |
| promxy.extraEnv | list | `[]` |  |
| promxy.extraEnvFrom | list | `[]` |  |
| promxy.image.registry | string | `"quay.io"` |  |
| promxy.image.repository | string | `"jacksontj/promxy"` |  |
| promxy.image.tag | string | `"v0.0.93@sha256:ac0c425466a2bc81bdbd57dc5ea9dd6a6a97184c197de8bdd0583851e8b8ee02"` |  |
| promxy.nodeSelector | object | `{}` |  |
| promxy.podAnnotations | object | `{}` |  |
| promxy.podLabels | object | `{}` |  |
| promxy.podManagementPolicy | string | `"Parallel"` |  |
| promxy.podSecurityContext.fsGroup | int | `2000` |  |
| promxy.podSecurityContext.runAsGroup | int | `3000` |  |
| promxy.podSecurityContext.runAsNonRoot | bool | `true` |  |
| promxy.podSecurityContext.runAsUser | int | `1000` |  |
| promxy.priorityClassName | string | `nil` |  |
| promxy.replicas | int | `1` |  |
| promxy.resources.limits.memory | string | `"64Mi"` |  |
| promxy.resources.requests.cpu | string | `"50m"` |  |
| promxy.resources.requests.memory | string | `"64Mi"` |  |
| promxy.selectorLabels | object | `{}` |  |
| promxy.service.annotations | object | `{}` |  |
| promxy.service.labels | object | `{}` |  |
| promxy.terminationGracePeriodSeconds | int | `30` |  |
| promxy.tolerations | list | `[]` |  |
| promxy.topologySpauthProxyConstraints | list | `[]` |  |
| victoria-metrics-single-1.rbac.create | bool | `false` |  |
| victoria-metrics-single-1.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].key | string | `"app.kubernetes.io/name"` |  |
| victoria-metrics-single-1.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].operator | string | `"In"` |  |
| victoria-metrics-single-1.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].values[0] | string | `"victoria-metrics-single-2"` |  |
| victoria-metrics-single-1.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].topologyKey | string | `"topology.kubernetes.io/zone"` |  |
| victoria-metrics-single-1.server.image.pullPolicy | string | `"Always"` |  |
| victoria-metrics-single-1.server.podSecurityContext.fsGroup | int | `2000` |  |
| victoria-metrics-single-1.server.podSecurityContext.runAsGroup | int | `3000` |  |
| victoria-metrics-single-1.server.podSecurityContext.runAsUser | int | `1000` |  |
| victoria-metrics-single-1.server.resources.limits.memory | string | `"1024Mi"` |  |
| victoria-metrics-single-1.server.resources.requests.cpu | string | `"200m"` |  |
| victoria-metrics-single-1.server.resources.requests.memory | string | `"1024Mi"` |  |
| victoria-metrics-single-1.server.retentionPeriod | string | `"90d"` | Data retention period |
| victoria-metrics-single-1.server.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| victoria-metrics-single-1.server.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| victoria-metrics-single-1.server.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| victoria-metrics-single-1.server.serviceMonitor.enabled | bool | `true` |  |
| victoria-metrics-single-1.server.serviceMonitor.extraLabels."netic.dk/monitoring" | string | `"true"` |  |
| victoria-metrics-single-2.rbac.create | bool | `false` |  |
| victoria-metrics-single-2.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].key | string | `"app.kubernetes.io/name"` |  |
| victoria-metrics-single-2.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].operator | string | `"In"` |  |
| victoria-metrics-single-2.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].labelSelector.matchExpressions[0].values[0] | string | `"victoria-metrics-single-1"` |  |
| victoria-metrics-single-2.server.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0].topologyKey | string | `"topology.kubernetes.io/zone"` |  |
| victoria-metrics-single-2.server.image.pullPolicy | string | `"Always"` |  |
| victoria-metrics-single-2.server.podSecurityContext.fsGroup | int | `2000` |  |
| victoria-metrics-single-2.server.podSecurityContext.runAsGroup | int | `3000` |  |
| victoria-metrics-single-2.server.podSecurityContext.runAsUser | int | `1000` |  |
| victoria-metrics-single-2.server.resources.limits.memory | string | `"1024Mi"` |  |
| victoria-metrics-single-2.server.resources.requests.cpu | string | `"200m"` |  |
| victoria-metrics-single-2.server.resources.requests.memory | string | `"1024Mi"` |  |
| victoria-metrics-single-2.server.retentionPeriod | string | `"90d"` | Data retention period |
| victoria-metrics-single-2.server.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| victoria-metrics-single-2.server.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| victoria-metrics-single-2.server.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| victoria-metrics-single-2.server.serviceMonitor.enabled | bool | `true` |  |
| victoria-metrics-single-2.server.serviceMonitor.extraLabels."netic.dk/monitoring" | string | `"true"` |  |
| victoriaMetrics.persistentVolume.size | string | `"5Gi"` | Size of the volume. Should be calculated based on the metrics you send and retention policy you set. |
