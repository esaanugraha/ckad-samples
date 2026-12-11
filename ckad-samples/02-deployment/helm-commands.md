# =====================================================================
# CKAD 02 - Helm (deploy paket yang sudah ada)
# =====================================================================
# Di CKAD biasanya TIDAK menulis chart, tetapi memakai chart siap pakai
# dari repo, mengubah values, lalu upgrade/rollback.

# 1. Tambah repository dan cari chart
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/nginx
helm show values bitnami/nginx > values-custom.yaml

# 2. Install / upgrade (--install = install bila belum ada, upgrade bila ada)
helm upgrade --install web bitnami/nginx \
  --namespace demo --create-namespace \
  --set replicaCount=2 \
  -f values-custom.yaml \
  --atomic --timeout 3m        # --atomic: rollback otomatis bila gagal

# 3. Lihat dan kelola
helm list -A                   # daftar release
helm status web -n demo
helm get values web -n demo    # values yang dipakai
helm get manifest web -n demo  # YAML hasil render
helm history web -n demo
helm rollback web 1 -n demo    # kembali ke revisi 1

# 4. Bersihkan
helm uninstall web -n demo

# 5. Chart lokal (folder di sebelah file ini)
#    helm lint ./mychart
#    helm template web ./mychart              # render tanpa apply (aman)
#    helm install web ./mychart -f ./mychart/values-prod.yaml --dry-run
#    helm upgrade --install web ./mychart -f ./mychart/values-prod.yaml

# Urutan pembacaan template:
#   values.yaml  ->  -f file1.yaml  ->  -f file2.yaml  ->  --set key=value
#   Nilai paling kanan menang. --set string kosong pakai --set-string.
