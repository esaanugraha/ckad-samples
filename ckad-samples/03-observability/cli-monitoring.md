# =====================================================================
# CKAD 03 - Alat CLI untuk monitoring dan log
# =====================================================================
# Tidak perlu YAML. Ini daftar perintah yang sering keluar di soal CKAD.

# ---------- Melihat status ----------
kubectl get pods -o wide                  # lihat node dan IP Pod
kubectl get pods -A --field-selector status.phase!=Running
kubectl get all -n demo
kubectl get events -n demo --sort-by=.lastTimestamp | tail -20
kubectl describe pod <nama>               # lihat Events di bagian bawah

# ---------- Pemakaian resource (butuh metrics-server) ----------
kubectl top nodes
kubectl top pods -n demo --sort-by=memory
kubectl top pod <nama> --containers

# ---------- Log ----------
kubectl logs <pod>                        # container pertama
kubectl logs <pod> -c sidecar             # container tertentu di Pod multi-container
kubectl logs <pod> --previous             # log container yang sudah restart
kubectl logs <pod> -f --tail=100          # ikuti log, 100 baris terakhir
kubectl logs -l app=web --prefix --tail=20  # log semua Pod dengan label sama
kubectl logs job/db-migrate               # log dari Job
kubectl logs deploy/web                   # log lewat Deployment

# ---------- Status Pod yang tidak jelas ----------
# Pending          : tidak ada node cocok / resource kurang -> describe pod
# ImagePullBackOff : nama image salah / butuh imagePullSecret
# CrashLoopBackOff : app error -> kubectl logs <pod> --previous
# CreateContainerConfigError : ConfigMap/Secret yang dirujuk tidak ada
# Terminating (lama): finalizer / node mati
kubectl get pod <nama> -o yaml | grep -A5 status

# ---------- Melihat manifest objek yang sudah ada ----------
kubectl get deploy web -o yaml            # salin lalu ubah
kubectl get svc web -o jsonpath='{.spec.ports[*].port}'
kubectl explain pod.spec.containers.livenessProbe.httpGet --recursive
