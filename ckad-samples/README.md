# Contoh Manifest CKAD

Folder ini berisi contoh manifest YAML untuk 5 domain CKAD. Setiap file
punya komentar penjelasan di dalamnya. File `.md` berisi catatan dan perintah
`kubectl` yang sering dipakai saat ujian.

Target versi: Kubernetes v1.29.

## Peta materi

| Domain (bobot)                          | Folder                      | File                                                                 |
| --------------------------------------- | --------------------------- | -------------------------------------------------------------------- |
| Application Design and Build (20%)      | `01-design-build/`          | `images.yaml`, `deployment.yaml`, `workload-kinds.yaml`, `multicontainer-patterns.yaml`, `volumes.yaml`, `statefulset.yaml` |
| Application Deployment (20%)            | `02-deployment/`            | `rolling-update.yaml`, `blue-green.yaml`, `canary.yaml`, `kustomize/`, `helm/mychart/`, `helm-commands.md` |
| Application Observability and Maintenance (15%) | `03-observability/` | `probes.yaml`, `cli-monitoring.md`, `debugging.md`, `api-deprecations.md` |
| Application Environment, Configuration and Security (25%) | `04-env-config-security/` | `configmap.yaml`, `secrets.yaml`, `serviceaccount-rbac.yaml`, `security-context.yaml`, `resources-quota-limitrange.yaml`, `crd-operator.yaml` |
| Services and Networking (20%)           | `05-services-networking/`   | `services.yaml`, `networkpolicy.yaml`, `ingress.yaml`                 |

## Ringkasan tiap domain

### 1. Application Design and Build

- **Image**: pilih image dan tag yang jelas. Pakai `imagePullPolicy` dan
  `imagePullSecrets` untuk registry privat. Dockerfile multi-stage membuat
  image lebih kecil.
- **Workload**: Deployment (stateless), DaemonSet (satu Pod per node),
  Job/CronJob (sekali jalan/terjadwal), StatefulSet (identitas stabil).
- **Multi-container**: `initContainers` jalan sebelum container utama.
  Sidecar, ambassador, dan adapter jalan bersama container utama dan berbagi
  network serta volume.
- **Volume**: `emptyDir` sementara. `PersistentVolumeClaim` permanen.
- **StatefulSet**: nama Pod dan disk tetap per Pod. Butuh Service headless
  (`clusterIP: None`) dan `volumeClaimTemplates`.

### 2. Application Deployment

- **Rolling update**: atur `maxSurge` dan `maxUnavailable`. Pakai
  `kubectl rollout status|history|undo|restart`.
- **Blue/green**: dua Deployment, lalu tukar selector Service.
- **Canary**: dua Deployment dengan label sama, porsi trafik lewat jumlah
  replika, atau lewat anotasi canary di Ingress.
- **Kustomize**: `base/` plus `overlays/dev` dan `overlays/prod`.
  Jalankan `kubectl apply -k overlays/prod`.
- **Helm**: `helm upgrade --install` untuk deploy, `helm rollback` untuk
  kembali ke revisi lama.

### 3. Application Observability and Maintenance

- **Probe**: liveness (restart), readiness (keluar dari Service), startup
  (app lambat). Jenis: httpGet, tcpSocket, exec, grpc.
- **API deprecation**: cek dengan `kubectl api-resources`. Contoh:
  CronJob pindah ke `batch/v1`, Ingress ke `networking.k8s.io/v1`.
- **Monitoring**: `kubectl top`, `kubectl get events --sort-by=.lastTimestamp`.
- **Log**: `kubectl logs -c <container>`, `--previous`, `-l app=x`.
- **Debug**: `kubectl debug`, ephemeral container, Pod `netshoot` untuk uji
  DNS dan port.

### 4. Application Environment, Configuration and Security

- **ConfigMap** dan **Secret**: pakai `envFrom`, `valueFrom`, atau volume.
  Secret hanya base64, bukan enkripsi.
- **Requests/limits**: `requests` dipakai scheduler, `limits` adalah batas
  pakai. Ini juga menentukan QoS class.
- **Quota**: `ResourceQuota` membatasi total namespace. `LimitRange` memberi
  default dan batas per container.
- **ServiceAccount + RBAC**: Role (satu namespace) atau ClusterRole (semua
  namespace), dihubungkan dengan RoleBinding. Uji dengan `kubectl auth can-i`.
- **SecurityContext**: `runAsNonRoot`, `readOnlyRootFilesystem`,
  `allowPrivilegeEscalation: false`, dan `capabilities.drop: ["ALL"]`.
- **CRD/Operator**: temukan dengan `kubectl api-resources` dan
  `kubectl get crd`. Pakai objek custom seperti objek biasa.

### 5. Services and Networking

- **Service**: ClusterIP, NodePort, LoadBalancer, ExternalName, headless.
  Selector harus cocok dengan label Pod.
- **NetworkPolicy**: default allow. Setelah ada policy yang memilih Pod,
  trafik lain ditolak. Ingat mengizinkan UDP/TCP 53 untuk DNS.
- **Ingress**: butuh Ingress Controller. Atur `ingressClassName`, `rules`
  (host dan path), serta `tls`.

## Cara memakai

```bash
# 1. Buat namespace latihan
kubectl create namespace demo

# 2. Lihat hasil render tanpa apply (aman)
kubectl kustomize ckad-samples/02-deployment/kustomize/overlays/prod
helm template web ckad-samples/02-deployment/helm/mychart

# 3. Validasi satu file (butuh cluster)
kubectl apply -f ckad-samples/01-design-build/deployment.yaml --dry-run=server

# 4. Terapkan
kubectl apply -f ckad-samples/01-design-build/deployment.yaml -n demo
```

## Urutan latihan yang disarankan

1. `01-design-build/deployment.yaml` lalu scale, update image, rollback.
2. `01-design-build/multicontainer-patterns.yaml` lalu baca log tiap container.
3. `01-design-build/volumes.yaml` lalu cek `kubectl get pv,pvc`.
4. `01-design-build/statefulset.yaml` lalu cek nama Pod dan PVC per Pod.
5. `02-deployment/rolling-update.yaml` lalu `kubectl rollout undo`.
6. `02-deployment/blue-green.yaml` lalu tukar selector Service.
7. `02-deployment/kustomize/` lalu `kubectl apply -k overlays/dev`.
8. `04-env-config-security/configmap.yaml` dan `secrets.yaml` lalu cek env di Pod.
9. `05-services-networking/services.yaml` lalu uji dengan `kubectl run` busybox.
10. `05-services-networking/networkpolicy.yaml` lalu uji trafik yang ditolak.
11. `03-observability/probes.yaml` lalu rusak probe dan lihat restart.

## Bersihkan

```bash
kubectl delete -f ckad-samples/01-design-build/
kubectl delete -f ckad-samples/03-observability/probes.yaml
kubectl delete -f ckad-samples/04-env-config-security/
kubectl delete -f ckad-samples/05-services-networking/
kubectl delete -k ckad-samples/02-deployment/kustomize/overlays/dev
helm uninstall web
kubectl delete namespace demo
```

Catatan:

- Beberapa contoh memakai `hostPath` dan image contoh. Untuk latihan lokal
  dengan kind/minikube, ubah path dan image sesuai cluster Anda.
- Contoh Blue/Green, Canary, Ingress, dan NetworkPolicy butuh cluster yang
  sudah punya Ingress Controller dan CNI pendukung.
