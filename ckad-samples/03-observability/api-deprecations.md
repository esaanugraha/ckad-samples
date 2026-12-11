# =====================================================================
# CKAD 03 - API deprecation
# =====================================================================
# Setiap versi Kubernetes menghapus API lama. Bila manifest masih memakai
# apiVersion yang dihapus, error: "no matches for kind ... in version ...".
#
# Contoh perubahan penting:
#   extensions/v1beta1 Deployment, DaemonSet, ReplicaSet  -> apps/v1      (v1.16)
#   apps/v1beta2                                          -> apps/v1      (v1.16)
#   batch/v1beta1 CronJob                                 -> batch/v1     (v1.25)
#   policy/v1beta1 PodDisruptionBudget                    -> policy/v1    (v1.25)
#   policy/v1beta1 PodSecurityPolicy                      -> dihapus      (v1.25)
#   autoscaling/v2beta1, v2beta2 HorizontalPodAutoscaler  -> autoscaling/v2 (v1.26)
#   networking.k8s.io/v1beta1 Ingress                     -> networking.k8s.io/v1 (v1.22)
#   extensions/v1beta1 Ingress                            -> networking.k8s.io/v1
#   apiextensions.k8s.io/v1beta1 CRD                      -> apiextensions.k8s.io/v1
#   admissionregistration.k8s.io/v1beta1                  -> .../v1
#
# Cek API mana yang tersedia di cluster (cara paling aman):
#   kubectl api-resources | grep -i ingress
#   kubectl api-versions | grep networking
#   kubectl explain ingress.spec.rules
#
# Cari API usang di banyak file (contoh: Ingress lama):
#   kubectl create --dry-run=client -f . -o name 2>&1 | head
#   kubectl convert -f old.yaml --output-version networking.k8s.io/v1
#     (butuh plugin kubectl-convert; di CKAD lebih cepat: perbaiki manual)
#
# Contoh Ingress versi baru (perhatikan "pathType" dan "service.name"):
# ---
# apiVersion: networking.k8s.io/v1
# kind: Ingress
# spec:
#   rules:
#     - http:
#         paths:
#           - path: /
#             pathType: Prefix
#             backend:
#               service:
#                 name: web
#                 port:
#                   number: 80
#
# Aturan praktis saat ujian: selalu pakai apiVersion terbaru yang tertera di
# dokumentasi resmi, dan verifikasi dengan "kubectl api-resources".
