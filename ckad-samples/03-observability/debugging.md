# =====================================================================
# CKAD 03 - Debugging di Kubernetes
# =====================================================================
# 1. Debug Pod yang gagal: describe -> logs -> exec
# 2. Debug tanpa shell di image: ephemeral container / kubectl debug
# 3. Debug Service: cek endpoint, DNS, port

# ---------- Pod sementara untuk uji jaringan ----------
apiVersion: v1
kind: Pod
metadata:
  name: netshoot
  labels:
    app: netshoot
spec:
  containers:
    - name: netshoot
      image: nicolaka/netshoot:latest
      command: ["sleep", "3600"]
---
# Perintah debug (tanpa YAML):
#   kubectl run netshoot --image=nicolaka/netshoot --restart=Never -- sleep 3600
#   kubectl exec -it netshoot -- nslookup web.demo.svc.cluster.local
#   kubectl exec -it netshoot -- curl -v http://web.demo:80
#   kubectl exec -it netshoot -- nc -zv web.demo 80
#
# Ephemeral container (image asli tanpa shell, misal distroless):
#   kubectl debug -it <pod> --image=busybox:1.36 --target=app -- sh
#
# Menyalin Pod dan mengubah command (Pod asli tidak disentuh):
#   kubectl debug <pod> --copy-to=debug-pod --container=app -- sleep 3600
#
# Debug node (melihat filesystem node):
#   kubectl debug node/<nama-node> -it --image=busybox
#
# Masalah umum dan penyebabnya:
#   ImagePullBackOff         -> image/nama tag salah, atau ImagePullSecret tidak ada
#   CrashLoopBackOff         -> app crash; cek "kubectl logs --previous"
#   Pending                  -> resource kurang, nodeSelector/affinity salah, PVC belum Bound
#   CreateContainerConfig   -> ConfigMap/Secret yang dirujuk tidak ada atau key salah
#   Service tidak menjawab   -> selector Service tidak cocok dengan label Pod (cek
#                               "kubectl get endpointslices -l kubernetes.io/service-name=<svc>")
#   DNS gagal                -> coba FQDN: <svc>.<ns>.svc.cluster.local; cek CoreDNS
#
# Hapus Pod debug setelah selesai: kubectl delete pod netshoot
