---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: be519a58c4b6327736b6a30affd659e6cad2e7009c1b7e2d78a662b75148b746
---

---
title: Menerapkan di Kubernetes
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes
description: Instal server Claude Managed Agents yang di-host sendiri dan sandbox-nya pada klaster Kubernetes dengan dua Helm chart dalam arsip rilis, lalu jalankan sesi pertama di pod sandbox.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Halaman ini membawa “cluster” (klaster) Google Kubernetes Engine (GKE) yang kosong hingga menjadi sesi yang menjalankan alat di pod sandbox. Halaman ini menggunakan dua Helm chart dalam arsip rilis, yang menjalankan seluruh stack pada klaster:

* **`cma-server`:** Menerapkan skema database dan menjalankan dua server di belakang sebuah Service, di “namespace” (ruang nama) `cma-server`.
* **`cma-sandboxes`:** Menjalankan sebuah dispatcher dan pod sandbox di namespace `cma`. Dispatcher melakukan polling ke server untuk mencari pekerjaan dan memberi setiap sesi pod sandbox-nya sendiri, tempat sebuah worker menjalankan alat shell dan file milik agen.

Database PostgreSQL Anda tetap berada di luar keduanya. Pada jenis klaster lain, langkah-langkahnya sama, tetapi prasyarat klaster dan beberapa nilai chart berbeda. Lihat [Klaster lain](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#other-clusters).

## Prasyarat

* **Sebuah klaster:** Kubernetes 1.30 atau lebih baru, dengan:

  * Controller Agent Sandbox (di GKE, [add-on Agent Sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#set-up-the-add-on-on-gke))
  * Node yang menjalankan gVisor (di GKE, [node pool GKE Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/sandbox-pods))
  * Plugin jaringan yang menerapkan NetworkPolicy (di GKE, Dataplane V2 atau Calico)

* **Sebuah database:** PostgreSQL 16 atau lebih baru yang dapat dijangkau oleh klaster.

* **Sebuah registry:** Registry tempat klaster dapat menarik image. Anda membangun image sendiri.

* **Sebuah kunci API Claude:** Server menggunakannya untuk panggilan model. Untuk menggunakan penyedia lain, lihat [Penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider).

* **Izin:** Hak cluster-admin atau yang setara. Instalasi membuat namespace, Role, dan sebuah ClusterRoleBinding.

* **Alat di mesin Anda:** `helm`, `kubectl`, `docker buildx`, `openssl`, dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

* **Arsip rilis:** Untuk meminta akses ke unduhan, hubungi tim akun Anthropic Anda. Jika organisasi Anda sudah memiliki akses, ikuti catatan di bagian atas halaman ini. Setelah Anda mengunduh arsip, ekstrak arsip tersebut. Jalankan setiap perintah di halaman ini dari direktori teratasnya.

## Menginstal stack

<Steps>
  <Step title="Membangun dan mendorong image">
    Atur variabel-variabel ini ke nilai milik Anda. `PLATFORM` adalah arsitektur node Anda. `TAG` adalah versi rilis, yang ada di nama arsip setelah `v`. Kedua chart mengharapkan image yang menggunakan versi ini sebagai tag-nya.

    ```bash
    REGISTRY=us-docker.pkg.dev/my-project/cma
    TAG=1.2.3
    PLATFORM=linux/amd64
    ```

    Kemudian bangun dan dorong ketiga image tersebut:

    ```bash
    docker buildx build --platform "$PLATFORM" -f kubernetes/server/Dockerfile -t "$REGISTRY/cma-server-image:$TAG" --push .
    docker buildx build --platform "$PLATFORM" -f kubernetes/dispatcher/Dockerfile -t "$REGISTRY/cma-dispatcher:$TAG" --push .
    docker buildx build --platform "$PLATFORM" -t "$REGISTRY/cma-sandbox:$TAG" --push kubernetes/sandbox
    ```
  </Step>

  <Step title="Membuat file secrets dan database">
    Buat sebuah file berisi kata sandi database yang dihasilkan dan placeholder untuk kunci API Claude Anda:

    ```bash
    cat > secrets.env <<EOF
    PG_PASSWORD=$(openssl rand -hex 32)
    UPSTREAM_KEY=sk-ant-...
    EOF
    chmod 600 secrets.env
    ```

    Buka `secrets.env` di editor dan ganti `sk-ant-...` dengan kunci API Claude Anda. Kemudian hubungkan ke server database Anda sebagai administrator, misalnya dengan `psql`. Jalankan SQL ini, dengan nilai `PG_PASSWORD` sebagai pengganti `...`:

    ```sql
    CREATE ROLE cma_server LOGIN PASSWORD '...';
    GRANT cma_server TO CURRENT_USER;
    CREATE DATABASE cma_server OWNER cma_server;
    ```
  </Step>

  <Step title="Membuat namespace dan Secret untuk server">
    Buat namespace milik server dan Secret-nya:

    ```bash
    source secrets.env
    ENCRYPTION_KEY=$(openssl rand -base64 32)
    kubectl create namespace cma-server
    kubectl label namespace cma-server pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
    kubectl -n cma-server create secret generic cma-server-db --from-env-file=/dev/stdin <<EOF
    PGPASSWORD=$PG_PASSWORD
    EOF
    kubectl -n cma-server create secret generic cma-server-keys --from-env-file=/dev/stdin <<EOF
    CMA_SERVER__API_KEY=$(openssl rand -hex 32)
    CMA_STORE__CREDENTIALS_ENCRYPTION_KEY=$ENCRYPTION_KEY
    EOF
    kubectl -n cma-server create secret generic cma-server-upstream --from-env-file=/dev/stdin <<EOF
    ANTHROPIC_API_KEY=$UPSTREAM_KEY
    EOF
    ```

    Cetak kunci enkripsi dengan `echo "$ENCRYPTION_KEY"`, dan simpan salinannya di luar klaster. Server menggunakan kunci ini untuk mengenkripsi kredensial yang disimpannya, dan database yang dipulihkan membutuhkannya. Kemudian hapus `secrets.env`. Secret `cma-server-db` menyimpan kata sandi database.
  </Step>

  <Step title="Membuat namespace dan sertifikat untuk sandbox">
    Buat namespace untuk sandbox, serta sertifikat yang disajikan oleh dispatcher dan dipercaya oleh sandbox:

    ```bash
    kubectl create namespace cma
    kubectl label namespace cma pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
    (umask 077 && openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-384 -pkeyopt ec_param_enc:named_curve -nodes -days 825 \
      -subj "/CN=cma-dispatcher.cma.svc" \
      -addext "subjectAltName=DNS:cma-dispatcher.cma.svc,DNS:cma-dispatcher.cma.svc.cluster.local" \
      -keyout tls.key -out tls.crt)
    kubectl -n cma create secret tls cma-dispatcher-tls --cert=tls.crt --key=tls.key --dry-run=client -o yaml | kubectl apply -f - &&
    kubectl -n cma create configmap cma-dispatcher-ca --from-file=ca.crt=tls.crt --dry-run=client -o yaml | kubectl apply -f - && rm -f tls.key
    ```
  </Step>

  <Step title="Menginstal server">
    Simpan ini sebagai `cma-server-values.yaml`, dengan registry Anda dan alamat database Anda:

    ```yaml
    earlierNames: false   # a new install
    image:
      registry: us-docker.pkg.dev/my-project/cma   # REGISTRY in the build commands
    database:
      # If the database doesn't store passwords as SCRAM, leave out require_auth.
      url: host=10.20.0.5 port=5432 user=cma_server dbname=cma_server sslmode=require require_auth=scram-sha-256   # your database's address
    environments:
      - name: default
        namespace: cma
    ```

    Tambahkan baris ini di tingkat teratas file. Ganti `1.2.3` dengan versi yang Anda atur sebagai `TAG` pada langkah pertama:

    ```yaml
    release: 1.2.3
    ```

    Tanpa `release`, instalasi tetap berhasil, tetapi chart menolak setiap `helm upgrade` berikutnya, bahkan yang hanya mengubah satu pengaturan.

    Kemudian instal chart tersebut:

    ```bash
    helm install cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
    kubectl -n cma-server logs job/cma-server-environment-default
    ```

    Instalasi ini membuat environment `default` dan menyimpan kuncinya di Secret `cma-environment` di namespace `cma`. Perintah kedua mencetak satu baris yang diawali `filled Secret cma/cma-environment`. Jika `helm install` pertama gagal, jalankan `helm uninstall` untuk rilis tersebut sebelum Anda menginstal lagi.
  </Step>

  <Step title="Menemukan alamat klaster yang akan diblokir">
    Instalasi ini memungkinkan sandbox menjangkau internet publik. Endpoint API klaster biasanya memiliki alamat publik, sehingga sandbox juga dapat menjangkaunya. Untuk memblokirnya, Anda mencantumkan alamatnya di bawah `egress.clusterCIDRs` pada langkah berikutnya.

    Untuk mencetak alamat tersebut, jalankan `gcloud container clusters describe my-cluster --format 'value(endpoint)'` dengan nama klaster Anda.

    Chart itu sendiri memblokir rentang privat `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, dan `100.64.0.0/10`. Jika klaster Anda memiliki rentang pod, service, atau node di luar keempat rentang tersebut, cantumkan juga rentang itu.
  </Step>

  <Step title="Menginstal sandbox">
    <Warning>
      Dengan `egress.mode: publicInternet`, kode di sandbox dapat mengirim data apa pun yang dapat dibacanya ke internet publik. Jika agen Anda menangani data sensitif atau konten yang tidak tepercaya, [pilih mode yang lebih sempit](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#what-sandboxes-can-reach) sebelum Anda menginstal.
    </Warning>

    Simpan ini sebagai `cma-values.yaml`, dengan registry Anda dan alamat dari langkah sebelumnya:

    ```yaml
    platform: gke
    image:
      registry: us-docker.pkg.dev/my-project/cma   # REGISTRY in the build commands
    egress:
      mode: publicInternet
      clusterCIDRs:
        - 203.0.113.10/32                          # the cluster's API endpoint
      cmaServer:
        pods:
          namespace: cma-server
          matchLabels:
            anthropic.com/role: server
        port: 8400
    ```

    Salin baris `release` dari `cma-server-values.yaml` ke file ini, karena chart ini juga menolak `helm upgrade` tanpanya.

    `egress.cmaServer` membuka jalur ke server Anda.

    Jika klaster Anda menggunakan salah satu penyiapan DNS ini, tambahkan satu baris ke file tersebut:

    * **Cloud DNS for GKE, yang digunakan oleh klaster Autopilot:** `gke: {dns: cloudDns}`
    * **NodeLocal DNSCache:** `gke: {dns: nodeLocalCache, kubeDnsUpstreamIP: <address>}`. Untuk mencetak alamat tersebut, jalankan `kubectl -n kube-system get svc kube-dns-upstream -o jsonpath='{.spec.clusterIP}'`.

    Secara default, sandbox tidak dapat dimulai saat registry Anda tidak aktif. Untuk menggunakan image yang sudah ada di node, atur `image.pullPolicy` ke `IfNotPresent`. Dengan kebijakan tersebut, jangan pernah menggunakan ulang sebuah tag, atau node akan terus menjalankan image lama.

    Kemudian instal chart tersebut:

    ```bash
    helm install cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

## Menjalankan sesi

Langkah-langkah ini menggunakan nama dari instalasi baru. Jika file values server Anda memiliki `earlierNames: true`, temukan nama yang harus digunakan sebagai gantinya di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).

<Steps>
  <Step title="Meneruskan port server">
    Di satu terminal, teruskan port server ke mesin Anda:

    ```bash
    kubectl -n cma-server port-forward --address 127.0.0.1 svc/cma-server 8400:8400
    ```

    Dengan `--address 127.0.0.1`, perintah tersebut gagal jika program lain sudah menggunakan port tersebut. Dalam hal itu, bebaskan port tersebut dan jalankan perintah lagi sebelum Anda melanjutkan, karena program tersebut dapat membaca kunci yang Anda kirim ke sana. Gunakan `127.0.0.1`, bukan `localhost`, untuk menjangkau server.
  </Step>

  <Step title="Mengarahkan CLI ke server Anda">
    Di terminal kedua, arahkan `ant` CLI ke port yang di-forward dan baca kunci API server dari Secret `cma-server-keys`:

    ```bash
    export ANTHROPIC_BASE_URL=http://127.0.0.1:8400
    export ANTHROPIC_API_KEY=$(kubectl -n cma-server get secret cma-server-keys -o jsonpath='{.data.CMA_SERVER__API_KEY}' | base64 -d)
    ```
  </Step>

  <Step title="Membuat agen dan memintanya menjalankan perintah">
    Ikuti tiga langkah dari [Jalankan sesi pertama Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/quickstart#run-your-first-session) di quickstart: Buat agen, Mulai sesi, dan Minta agen menjalankan perintah. Di Mulai sesi, ganti `compose-sandbox` dengan `default`, nama environment yang dibuat oleh chart.
  </Step>

  <Step title="Menemukan pod sandbox">
    Agen membalas dengan hostname pod yang menjalankan perintah tersebut. Di terminal ketiga, `kubectl -n cma get pods` menampilkan pod dengan nama itu di samping pod milik dispatcher. Secara default, pod tersebut hilang sekitar 5 menit setelah giliran agen berakhir. Jika pod tersebut tidak ada dalam daftar, minta agen menjalankan `hostname` lagi.

    Untuk keluar dari chat, tekan Ctrl+C.
  </Step>
</Steps>

## Menempatkan TLS di depan server

Server berbicara HTTP biasa pada port 8400, dan permintaan dari aplikasi Anda membawa kunci API server. Sebelum klien di luar klaster terhubung, tempatkan “load balancer” (penyeimbang beban) atau ingress yang melakukan terminasi TLS di depan Service `cma-server`. Komponen tersebut harus:

* Meneruskan path dan header permintaan tanpa perubahan.
* Menerima body permintaan hingga 32 MiB. Jika Anda menggunakan Files API, tetapkan [batas yang lebih tinggi untuk unggahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#considerations).
* Meneruskan respons tanpa buffer.
* Menetapkan batas waktu baca default 2 menit. Untuk permintaan Git, tetapkan batas waktu baca 10 menit untuk path yang cocok dengan `^/cma-[a-z]+/git/`.
* Mengirim lalu lintas hanya ke server yang siap. Service `cma-server` sudah melakukan ini. Load balancer yang menjangkau pod secara langsung harus memeriksa `/cma-server/readyz` pada setiap pod dan melewati pod yang mengembalikan `503`.
* Tidak pernah mengirim ulang `POST` yang sudah diterima oleh server.
* Tidak pernah menyimpan respons dalam cache.

Untuk memeriksanya dari luar klaster, jalankan `curl -s https://<host>/cma-server/healthz`. Responsnya adalah `{"status":"ok"}`.

## Apa yang dapat dijangkau sandbox

Di `cma-values.yaml`, `egress.mode` menentukan apa yang dapat dijangkau sandbox:

| `egress.mode` | Apa yang dapat dijangkau sandbox |
| ----- | ----- |
| `closed`, nilai default | Server Anda dan dispatcher, tanpa server DNS |
| `publicInternet` | Server Anda, dispatcher, server DNS, dan internet publik |
| `gateway` | Server Anda, dispatcher, dan, melalui egress gateway, host yang Anda cantumkan. Lihat [Aktifkan gateway di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#turn-on-the-gateway-on-kubernetes). |

“Prompt injection” (injeksi prompt) dapat membuat agen mengirim data ke alamat mana pun yang dapat dijangkau sandbox-nya. Gunakan mode tersempit yang masih memungkinkan perintah agen Anda berfungsi:

* **`closed`, jika perintah tidak memerlukan jaringan:** Perintah seperti `pip install` dan `curl` ke situs web gagal dalam mode ini. Lihat [Memblokir akses internet](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#closed-mode).
* **`gateway`, jika perintah hanya memerlukan host tertentu:** Cantumkan hanya host tersebut. Kode di sandbox dapat mengirim data ke host mana pun dalam daftar yang menerima unggahan, seperti host Git. Jangan cantumkan `api.anthropic.com`. Sandbox ini tidak memerlukannya, dan kode yang membawa kunci API pengembang miliknya sendiri dapat mengirim data keluar melaluinya. Jika Anda belum menginstal sandbox, ganti `upgrade` dengan `install` pada perintah `helm` terakhir dalam [langkah-langkah gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#install-the-gateway).
* **`publicInternet`, jika perintah memerlukan seluruh internet:** Gunakan hanya untuk agen yang tidak menangani data sensitif maupun konten yang tidak tepercaya.

Pilih mode sebelum Anda menjalankan sesi nyata. Setelah perubahan ke atau dari `closed` atau `gateway`, sandbox yang ada berhenti berfungsi, dan menggantinya akan menghapus file `/workspace` miliknya.

Mode ini hanya membatasi lalu lintas milik sandbox itu sendiri. Server Anda melakukan panggilan model dan terhubung ke server MCP, sehingga keduanya berfungsi dalam setiap mode. Agen tetap dapat mengirim data melalui keduanya.

### Memblokir akses internet

Di AKS, penuhi terlebih dahulu [persyaratan untuk mode `closed`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#other-clusters). Di klaster mana pun, sandbox tidak dimulai dalam mode ini jika dapat menjangkau server DNS di node-nya, seperti NodeLocal DNSCache. Lihat [Pemeriksaan saat startup](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#startup-checks).

Sandbox `closed` tidak memiliki DNS, sehingga memerlukan alamat IP server Anda. Cetak alamat tersebut setelah Anda menginstal server:

```bash
kubectl -n cma-server get svc cma-server -o jsonpath='{.spec.clusterIP}'
```

Jika file values server Anda memiliki `earlierNames: true`, Service tersebut bernama `cma-onprem`. Gunakan nama itu dalam perintah ini dan dalam nilai `name` pada blok berikutnya.

Di `cma-values.yaml`, ganti seluruh blok `egress` dengan blok ini dan atur alamat server Anda:

```yaml
egress:
  mode: closed
  closed:
    hosts:
      - name: cma-server.cma-server.svc
        address: 10.96.0.20   # your server's address
  cmaServer:
    pods:
      namespace: cma-server
      matchLabels:
        anthropic.com/role: server
    port: 8400
```

Kemudian, terapkan file tersebut:

* **Pada instalasi pertama:** Instal sandbox seperti pada langkah terakhir [Menginstal stack](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#install-the-stack).
* **Pada instalasi yang sudah ada:** Ini menghapus secara permanen file `/workspace` setiap sesi, bahkan jika sesi tersebut telah selesai. Biarkan sesi yang sedang berjalan selesai dan [salin file yang Anda perlukan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files) terlebih dahulu. Ikuti langkah “Hapus sandbox dari sesi-sesi sebelumnya” di [Instal gateway egress](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#install-the-gateway). Kemudian, jalankan `helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait`.

Data masih dapat keluar dari sandbox `closed`. Misalnya, kode yang membawa kunci atau token miliknya sendiri untuk server Anda dapat menyimpan data di sana. Sebelum agen melakukan pekerjaan nyata, [periksa bahwa ping diblokir](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#check-pings) dan [cegah sandbox menjangkau DNS klaster](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#cluster-dns). Kemudian, tinjau batasan lain dari mode ini di [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

### Memeriksa bahwa ping diblokir

Beberapa plugin jaringan, seperti kube-router di k3s, memungkinkan ping melewati kebijakan jaringan. Kode di sandbox kemudian dapat mengirim data ke alamat mana pun di dalam sebuah ping, apa pun `egress.mode` yang Anda atur.

Untuk menguji klaster Anda dan memblokir ping, ikuti langkah-langkah berikut:

1. Tampilkan daftar pod sandbox beserta alamatnya dengan `kubectl -n cma get pods -l anthropic.com/role=sandbox -o wide`.

2. Pilih dua pod yang sedang berjalan dan belum pernah menjalankan perintah dari sesi mana pun. Jika Anda tidak memiliki dua pod seperti itu, mulai dua sesi dari agen yang tidak memiliki alat dan kirimi masing-masing sebuah pesan.

3. Lakukan ping ke pod kedua dari pod pertama:

   ```bash
   kubectl -n cma exec <first-pod-name> -c worker -- ping -c 2 -W 2 <second-pod-address>
   ```

   Jika perintah tersebut melaporkan `100% packet loss`, ping diblokir, dan Anda sudah selesai. Error lain apa pun tidak membuktikan apa-apa, jadi perbaiki error tersebut dan ulangi pengujian.

4. Jika ping mendapat jawaban, jalankan perintah-perintah ini di setiap node sandbox dan atur agar node menjalankannya setiap kali boot.

   Ganti `veth` dengan prefiks antarmuka pod, yang ditampilkan oleh `ip link`. Jika antarmuka tersebut memiliki `master`, seperti `cni0` di k3s, tulis nama tersebut sebagai pengganti `veth+`:

   ```bash
   iptables -w -t mangle -I PREROUTING 1 -i veth+ -p icmp --icmp-type echo-request -j DROP
   ip6tables -w -t mangle -I PREROUTING 1 -i veth+ -p ipv6-icmp --icmpv6-type echo-request -j DROP
   ```

5. Ulangi ping dan pastikan ping tersebut melaporkan `100% packet loss`.

### Mencegah sandbox menjangkau DNS klaster

Kebijakan jaringan yang memberi semua pod akses ke DNS klaster juga memungkinkan sandbox mengirim data keluar melalui lookup. Dalam mode `closed` dan `gateway`, kecualikan pod berlabel `anthropic.com/role: sandbox` dari kebijakan seperti itu.

[Pemeriksaan saat startup](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#startup-checks) dapat gagal mendeteksi akses tersebut. Jalankan pemeriksaan DNS dalam [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) saat Anda menginstal dan setiap kali kebijakan Anda berubah.

### Pemeriksaan saat startup

Sandbox tidak dimulai jika dapat terhubung ke alamat yang seharusnya diblokir. Dalam setiap mode, sandbox menguji Service API klaster dan layanan metadata cloud. Dalam mode `closed` dan `gateway`, sandbox juga menguji alamat-alamat ini:

| Tujuan | Alamat | Port TCP |
| ----- | ----- | ----- |
| Internet | `1.1.1.1`, `2606:4700:4700::1111` | 53, 80, 443 |
| DNS klaster (hanya `closed`) | Server di `/etc/resolv.conf` milik pod | 53 |
| NodeLocal DNSCache | `169.254.20.10` | 53 |
| DNS Google Cloud | `169.254.169.254` | 53 |
| DNS Amazon VPC | `169.254.169.253`, `fd00:ec2::253` | 53 |
| LocalDNS di Azure Kubernetes Service (AKS) | `169.254.10.10`, `169.254.10.11` | 53 |
| DNS Azure | `168.63.129.16` | 53 |

Ketika pemeriksaan gagal, container `worker` milik sandbox mencatat `refusing to start: this pod can still reach`, diikuti sebuah alamat. Penyebab umum meliputi hal berikut:

* **Kebijakan tidak diterapkan:** Plugin jaringan Anda harus menerapkannya untuk versi IP alamat tersebut, termasuk IPv6.
* **Aturan Anda sendiri membuka alamat tersebut:** Kecualikan sandbox dari kebijakan jaringan atau aturan firewall host tersebut.
* **Alamat tersebut adalah server DNS milik node:** Nonaktifkan [LocalDNS di AKS](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#aks-localdns) atau [NodeLocal DNSCache](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/nodelocal-dns-cache), yang juga dapat menjawab di alamat DNS klaster. Perbarui nilai `gke.dns` apa pun di `cma-values.yaml` agar sesuai.

#### Menjalankan pemeriksaan sendiri

Sebelum Anda meningkatkan versi dalam mode `closed` atau `gateway`, uji alamat-alamat dalam tabel untuk mode Anda. Pilih pod sandbox seperti pada langkah 1 dan 2 dari [pemeriksaan ping](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#check-pings). Selama pod berjalan, gunakan perintah ini untuk setiap alamat dan port:

```bash
kubectl -n cma exec <pod-name> -c worker -- nc -z -w 3 <address> <port> && echo reachable
```

Jika perintah tersebut mencetak `reachable`, pemeriksaan saat startup akan gagal. Untuk alamat yang diblokir, `kubectl` hanya melaporkan kode keluar. Error tentang pod atau `nc` itu sendiri berarti pengujian tidak berjalan.

## Menyiapkan add-on di GKE

Add-on Agent Sandbox memerlukan setidaknya GKE 1.35.2-gke.1269000. Sebelum 1.36.3-gke.1767000, instalasi menggunakan API `v1alpha1` milik add-on, dan peningkatan GKE otomatis dapat merusak sandbox Anda.

Jika Anda menginstal rilis 0.16.0, tetaplah di GKE 1.35 dan [tahan peningkatan otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#hold-upgrades), karena GKE tidak dapat memindahkan klaster kembali ke versi minor yang lebih lama.

Untuk menyiapkan add-on bagi instalasi baru rilis terbaru, ikuti langkah-langkah berikut:

1. Jika memungkinkan, tingkatkan klaster ke 1.36.3-gke.1767000 atau yang lebih baru.
2. Aktifkan add-on dengan `gcloud beta container clusters update <cluster> --enable-agent-sandbox`. Jika add-on sudah aktif sebelumnya, [periksa apakah Anda perlu bermigrasi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path), bahkan jika Anda tidak memiliki sandbox.
3. Jika klaster masih berada pada versi yang lebih lama, [tahan peningkatan otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#hold-upgrades). Setelah Anda menginstal, [migrasikan sandbox Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#upgrade-gke) sebelum penahanan berakhir.

Di GKE 1.36.3-gke.1767000 atau yang lebih baru, hindari Helm 4.0.0 hingga 4.1.0. Dengan versi-versi tersebut, chart sandbox berhasil diinstal tetapi dapat menolak `helm upgrade` berikutnya.

## Klaster lain

Atur `platform` di `cma-values.yaml` ke `eks` untuk Amazon EKS, ke `aks` untuk Azure Kubernetes Service (AKS), atau ke `generic` untuk klaster lain mana pun. Ketiganya memerlukan controller Agent Sandbox upstream beserta ekstensinya, dan plugin jaringan yang menerapkan NetworkPolicy. Semuanya juga memerlukan:

* **Amazon EKS:** Node group dengan `runsc` milik gVisor yang terdaftar sebagai handler containerd bernama `runsc`. Beri label pada node dengan `cma.anthropic.com/sandbox-node=true`, dan beri taint dengan `cma.anthropic.com/sandbox-node=true:NoSchedule`. Chart mendaftarkan RuntimeClass `gvisor` terhadap handler tersebut.
* **AKS:** Node pool dengan Pod Sandboxing, dengan label dan taint yang sama seperti di Amazon EKS. Masukkan nama mesin kebijakan jaringan klaster (`cilium`, `calico`, atau `azure`) di `aks.networkPolicy`. Ujilah chart ini di klaster Anda sebelum agen melakukan pekerjaan nyata di sana.
* **Klaster lain mana pun:** Sebuah RuntimeClass untuk gVisor atau runtime tersandbox lainnya. Masukkan namanya di `runtimeClass.name`.

Di AKS, mode `closed` dan `gateway` memerlukan mesin `cilium`, [LocalDNS yang dinonaktifkan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#aks-localdns), dan penyiapan tambahan dari [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start). Dengan mesin lain, pertahankan `egress.mode: publicInternet`.

Jika node dari salah satu klaster ini tidak dapat menjalankan gVisor atau Kata, Anda dapat [menjalankan sandbox di bawah `runc`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes/runc). Sandbox kemudian berbagi kernel dengan node-nya, sehingga isolasinya lebih lemah.

Folder `kubernetes/chart/examples/` di dalam arsip berisi file values lengkap untuk setiap jenis klaster. Contoh Amazon EKS [menghapus file sesi setelah 7 hari idle](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume).

### Menonaktifkan LocalDNS di AKS

LocalDNS adalah proxy DNS di setiap node, dan AKS mungkin mengaktifkannya secara otomatis. Dalam [mode egress](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#what-sandboxes-can-reach) `closed` dan `gateway`, sandbox yang dapat menjangkaunya tidak dimulai. Untuk mode-mode tersebut, nonaktifkan LocalDNS di setiap pool yang dapat menjalankan sandbox atau egress gateway.

Simpan [template konfigurasi LocalDNS](https://learn.microsoft.com/azure/aks/localdns-custom) milik Microsoft sebagai `localdns.json` dan atur `mode` tingkat teratasnya ke `Disabled`. Untuk pool baru, berikan `--localdns-config ./localdns.json` ke `az aks nodepool add`.

Memperbarui pool yang sudah ada akan melakukan reimage pada node-nya, yang menghentikan perintah yang sedang berjalan tetapi mempertahankan file `/workspace`. Jika pengujian di [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) menunjukkan bahwa LocalDNS aktif, perbarui pool tersebut:

```bash
az aks nodepool update --resource-group my-group --cluster-name my-cluster --name mypool \
  --localdns-config ./localdns.json
```

## Membebaskan volume sesi

Dengan default chart, setiap sesi memiliki volume 10 GiB untuk `/workspace`. Volume tersebut tetap ada setelah pod sesi hilang, sehingga pesan berikutnya dari sesi tersebut menemukan file-filenya. Jika sebuah error mengakhiri sesi, dispatcher biasanya menghapus volume sesi tersebut dalam sekitar 5 menit.

Dengan `dispatcher.retentionDays` diatur, dispatcher dapat menghapus volume setelah sandbox sesinya berhenti selama jumlah hari tersebut. Sandbox berikutnya dari sesi tersebut kemudian dimulai tanpa file-file sesi di `/workspace`, kecuali clone baru dari repositorinya. Pilih jumlah hari yang lebih banyak daripada waktu tunggu terlama sebuah sesi untuk pesan ditambah gangguan layanan terlama Anda. Dispatcher dapat menyimpan volume lebih lama, jadi arsipkan sesi yang file-filenya harus dihapus.

| Untuk membebaskan | Lakukan ini |
| ----- | ----- |
| Volume satu sesi | Arsipkan sesi setelah gilirannya berakhir. Dispatcher biasanya menghapus volume tersebut dalam sekitar 5 menit. |
| Volume sesi yang tidak diarsipkan oleh siapa pun | Atur `dispatcher.retentionDays` di `cma-values.yaml`. Hari-hari saat sandbox berhenti sebelum Anda mengatur nilai tersebut juga dihitung, sehingga penghapusan dapat dimulai dalam sekitar 5 menit setelah Anda menerapkannya. Default chart, `0`, menonaktifkan fitur ini. |

Menghapus sesi juga membebaskan volumenya, biasanya dalam 20 menit. Dispatcher tidak membebaskan volume apa pun selama tidak dapat menjangkau server Anda atau selama server menolak kunci environment-nya.

Jika reclaim policy storage class Anda adalah `Retain`, disk volume dan file-filenya tetap ada setelah penghapusan apa pun, bahkan setelah penghapusan instalasi.

Beberapa rilis sebelumnya menyimpan [volume dari sesi yang dihapus](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#deleted-sessions-volumes). Meningkatkan dari salah satu rilis tersebut akan menghapus volume tersebut secara permanen, jadi salin terlebih dahulu file apa pun yang Anda perlukan.

Perintah-perintah di bagian ini ditujukan untuk GKE. Di klaster lain, gunakan `sandboxclaims` sebagai pengganti `sandboxes`.

Jika Anda menghapus sesi tanpa mengarsipkannya dan volumenya tetap ada, bebaskan volume tersebut sendiri:

1. Temukan ID sesi di log dispatcher. Perintah ini dapat mencetak satu baris untuk setiap sesi yang tampaknya telah dihapus dan masih memiliki volume, dengan ID setelah `session_id`:

   ```bash
   kubectl -n cma logs deployment/cma-dispatcher --since=6m \
     | grep "could not check the claim's session" | grep "403 Forbidden"
   ```

   Dispatcher menulis baris-baris ini setiap 5 menit. Jika sesi tersebut tidak tercantum, tunggu 5 menit lalu jalankan perintah itu lagi. Jika sesi tersebut masih tidak tercantum, jalankan `kubectl -n cma get sandboxes -l anthropic.com/session-id=<session-id>`. Jika perintah itu tidak menampilkan apa pun, volume tersebut sudah hilang. Jika perintah itu menampilkan sebuah sandbox, lanjutkan ke langkah 2 dengan ID tersebut.

2. Pastikan bahwa sesi tersebut telah dihapus. Dengan port yang di-forward dan `ANTHROPIC_API_KEY` yang diatur seperti di [Menjalankan sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#run-a-session), jalankan `ant --base-url http://127.0.0.1:8400 beta:sessions retrieve --session-id <session-id>`. Lanjutkan hanya jika jawabannya adalah `404 Not Found` dengan `Session not found`. Jika perintah tersebut mencetak sebuah sesi, berhenti: sesi tersebut belum dihapus.

3. Hapus objek Kubernetes yang memiliki volume tersebut. Kecuali reclaim policy-nya adalah `Retain`, file-file sesi ikut terhapus bersamanya:

   ```bash
   kubectl -n cma delete sandboxes -l anthropic.com/session-id=<session-id>
   ```

## Memperbarui kunci dan sertifikat

Kunci environment berlaku selama 365 hari, dan sertifikat dispatcher berlaku selama 825 hari. Perbarui masing-masing sebelum kedaluwarsa.

Dalam 30 hari terakhir masa berlaku kunci environment, server mencatat peringatan pada setiap permintaan yang menggunakan kunci tersebut. Peringatan tersebut diawali `environment key is within 30 days of expiry`.

### Memperbarui kunci environment yang dibuat oleh chart

Untuk melihat kapan kunci tersebut kedaluwarsa, jalankan `kubectl -n cma describe secret cma-environment`.

Jalankan dua perintah ini setidaknya sekali dalam 60 hari terakhir masa berlaku kunci, dari direktori teratas arsip rilis yang terinstal:

```bash
helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
kubectl -n cma rollout restart deployment/cma-dispatcher
```

Setiap kali perintah `helm upgrade` milik chart server dijalankan, perintah tersebut menyimpan kunci baru di Secret jika kunci kedaluwarsa dalam 60 hari. Tidak ada hal lain yang memperbarui kunci. Perintah kedua memulai ulang dispatcher agar membaca kunci baru.

### Memperbarui sertifikat dispatcher

Kembali ke langkah “Membuat namespace dan sertifikat untuk sandbox”. Ulangi perintah `openssl`-nya dan dua perintah `kubectl` setelahnya. Lalu mulai ulang dispatcher dengan `kubectl -n cma rollout restart deployment/cma-dispatcher`.

### Mengganti kunci environment untuk worker Anda sendiri

Chart hanya memperbarui kuncinya sendiri. Jika Anda membuat kunci sendiri, seperti di [Membuat environment dan kuncinya](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#create-an-environment-and-its-key), ganti kunci tersebut dengan CLI admin. CLI tersebut berada di direktori teratas arsip rilis.

Jalankan perintah-perintah tersebut di terminal kedua dari [Menjalankan sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#run-a-session), tempat `ANTHROPIC_API_KEY` berisi kunci API server. Biarkan port-forward tetap berjalan di terminal pertama. Jika Anda menjangkau server Anda di alamat lain, berikan alamat tersebut sebagai `-base-url`, dan Anda tidak memerlukan port-forward.

<Steps>
  <Step title="Membuat kunci baru untuk environment yang sama">
    Untuk `-env`, berikan ID environment:

    ```bash
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin mint-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs -key-file -
    ```

    Perintah ini mencetak kunci baru, dan mencetak ID serta waktu kedaluwarsa kunci pada standard error.
  </Step>

  <Step title="Memindahkan worker Anda ke kunci baru">
    Atur kunci baru sebagai `ANTHROPIC_ENVIRONMENT_KEY` untuk setiap proses yang melakukan polling, lalu mulai ulang proses tersebut.
  </Step>

  <Step title="Mencabut kunci lama">
    Worker yang masih menggunakan kunci yang telah dicabut akan menerima error `401` dan melepaskan sesi yang sedang dilayaninya. Untuk menemukan ID kunci lama, jalankan `list-keys` dengan flag `-base-url`, `-env`, dan `-key-file` yang sama. Ketika tidak ada lagi worker yang menggunakan kunci lama, cabut kunci tersebut berdasarkan ID itu:

    ```bash
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin revoke-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
      -key-id etok_01AbCdEfGhIjKlMnOpQrStUv -key-file -
    ```
  </Step>
</Steps>

## Memigrasikan sandbox untuk peningkatan GKE

Peningkatan otomatis GKE mengganti API `v1alpha1` milik add-on Agent Sandbox dengan `v1beta1`, sehingga sandbox Anda juga perlu dipindahkan.

### Siapa yang perlu bermigrasi

Lakukan migrasi jika klaster Anda atau instalasi chart sandbox mana pun masih menggunakan `v1alpha1`. Untuk memeriksa klaster, cetak versi tersimpannya:

```bash
kubectl get crd sandboxes.agents.x-k8s.io -o jsonpath='{.status.storedVersions}'
```

Ulangi untuk `sandboxclaims`, `sandboxtemplates`, dan `sandboxwarmpools`, masing-masing diikuti oleh `.extensions.agents.x-k8s.io`.

Untuk memeriksa instalasi setiap environment, jalankan `helm get manifest cma --namespace cma` dengan rilis Helm dan namespace milik environment tersebut. Kemudian, baca versi API dari objek `SandboxTemplate`.

Jika salah satu pemeriksaan menunjukkan `v1alpha1`, jalur Anda bergantung pada versi GKE Anda:

| Versi GKE | API | Yang harus dilakukan |
| ----- | ----- | ----- |
| Sebelum 1.36.3-gke.1767000 | GKE menyajikan `v1alpha1`. | [Tahan peningkatan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#hold-upgrades) lalu [pindah ke `v1beta1`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1). |
| 1.36.3-gke.1767000 atau lebih baru, tetapi sebelum 1.37.2-gke.1325000 | GKE menyajikan keduanya, dan [sandbox yang belum dipindahkan dapat rusak](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/known-issues#agentsandbox-v1alpha1-workload-failures). | Tahan peningkatan dan segera pindah. |
| 1.37.2-gke.1325000 atau lebih baru | GKE menghapus `v1alpha1`. Tanpa perpindahan, tidak ada sandbox yang dimulai. | [Pulihkan klaster](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#recover). Jangan mulai dengan perpindahan. |

Jika perpindahan sebelumnya berhenti di tengah jalan dan tidak ada pemeriksaan yang menunjukkan `v1alpha1`, jalankan [langkah 6 dari perpindahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1), yang aman untuk diulang.

### Menahan peningkatan otomatis

[Konfigurasikan pengecualian pemeliharaan](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/maintenance-windows-and-exclusions#configuring_a_maintenance_exclusion) untuk versi Anda dan selesaikan perpindahan sebelum pengecualian tersebut berakhir:

| Versi GKE | Pengecualian |
| ----- | ----- |
| 1.35 atau patch 1.36 mulai dari 1.36.3-gke.1767000 | `no_minor_upgrades` |
| Patch 1.36 yang lebih lama atau 1.37 | `no_upgrades`, yang durasinya dibatasi oleh GKE |

### Pindah ke `v1beta1`

Anda memerlukan hal-hal berikut:

* Server yang sudah menjalankan [rilis terbaru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade)
* Arsip rilis tersebut, dengan image-nya sudah didorong
* Helm 3 atau Helm 4.1.1 atau yang lebih baru
* Hak administrator klaster
* Sinkronisasi otomatis apa pun, seperti milik Argo CD, dinonaktifkan hingga sumbernya sesuai dengan perubahan Anda

Jika Anda juga meningkatkan Claude Managed Agents yang di-host sendiri, urutannya bergantung pada versi GKE Anda:

* **Sebelum 1.36.3-gke.1767000:** Selesaikan peningkatan tersebut terlebih dahulu dan pindah setelah Anda yakin akan mempertahankan rilis baru.
* **1.36.3-gke.1767000 atau lebih baru:** Tingkatkan chart server lalu ikuti [jalur untuk versi GKE Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path) sebagai pengganti `helm upgrade` untuk chart sandbox yang ada di panduan peningkatan.

Sandbox dapat berhenti berfungsi sejak peningkatan klaster hingga perpindahan selesai. Lakukan uji coba terlebih dahulu di klaster staging, lalu lakukan perpindahan saat hanya sedikit sesi yang berjalan.

<Steps>
  <Step title="Membuat GKE menyajikan kedua API">
    <Warning>
      GKE tidak dapat kembali ke 1.35, yang Anda perlukan untuk melakukan rollback ke rilis 0.16.0 atau yang lebih lama.
    </Warning>

    Jika klaster Anda lebih lama dari 1.36.3-gke.1767000, tingkatkan ke versi tersebut atau versi 1.36 yang lebih baru. Lanjutkan segera setelah perintah ini tidak mengembalikan error:

    ```bash
    kubectl -n cma get sandboxes.v1beta1.agents.x-k8s.io,sandboxclaims.v1beta1.extensions.agents.x-k8s.io,sandboxtemplates.v1beta1.extensions.agents.x-k8s.io,sandboxwarmpools.v1beta1.extensions.agents.x-k8s.io
    ```

    Jika Anda mendapatkan error `conversion webhook` dalam beberapa menit pertama, coba lagi.
  </Step>

  <Step title="Mengedit setiap file values sandbox">
    Di file values sandbox setiap environment (`cma-values.yaml`), hapus `gke.sandboxAPIVersion` jika Anda mengaturnya. Pastikan bahwa `image.tag` atau `image.references` apa pun sesuai dengan rilis server Anda.
  </Step>

  <Step title="Mengalihkan setiap environment">
    Dari direktori teratas arsip rilis server Anda, hapus warm pool, tingkatkan chart, lalu mulai ulang dispatcher dan egress gateway apa pun. Gunakan namespace, rilis Helm, file values, dan opsi `--set` milik setiap environment:

    ```bash
    kubectl -n cma delete sandboxwarmpools --all
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    kubectl -n cma rollout restart deployment
    ```

    Lanjutkan hanya setelah peningkatan berhasil. Jika gagal hanya dengan [konflik pada `.spec.replicas`](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#replicas-conflict), ulangi langkah ini dengan menambahkan `--force-conflicts` ke `helm upgrade`.
  </Step>

  <Step title="Menyimpan setiap objek sebagai v1beta1">
    Jika aplikasi lain menggunakan Agent Sandbox, [migrasikan objek milik aplikasi tersebut](https://agent-sandbox.sigs.k8s.io/docs/getting_started/api-migration-guide/) terlebih dahulu. Kemudian, jalankan loop ini, yang mencakup seluruh klaster:

    ```bash
    for type in sandboxes.agents.x-k8s.io sandboxclaims.extensions.agents.x-k8s.io \
      sandboxtemplates.extensions.agents.x-k8s.io \
      sandboxwarmpools.extensions.agents.x-k8s.io; do
      kubectl get "$type" -A \
        -o jsonpath='{range .items[*]}{.metadata.namespace} {.metadata.name}{"\n"}{end}' |
        while read -r namespace name; do
          kubectl -n "$namespace" patch "$type" "$name" --type=merge -p '{}'
        done
    done
    ```

    Perbaiki penyebab setiap patch yang ditolak, dan ulangi loop hingga setiap baris diakhiri dengan `patched (no change)`.
  </Step>

  <Step title="Mencatat v1beta1 sebagai satu-satunya versi tersimpan">
    <Warning>
      Selesaikan langkah 4 terlebih dahulu, karena Kubernetes tidak memeriksa apakah Anda telah melakukannya. Setelah `v1alpha1` hilang, Anda tidak dapat membaca atau menghapus objek yang terlewat.
    </Warning>

    Jalankan perintah-perintah ini sekali untuk klaster, atau versi GKE yang lebih baru akan menolak sandbox baru:

    ```bash
    kubectl patch crd sandboxes.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxclaims.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxtemplates.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxwarmpools.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    ```
  </Step>

  <Step title="Memperbarui owner reference">
    Jalankan loop ini untuk namespace setiap environment, agar sandbox yang dihapus tidak meninggalkan volume dan Secret:

    ```bash
    for object in $(kubectl -n cma get pvc,secrets,pods,services -o jsonpath='{range .items[?(@.metadata.ownerReferences[0].apiVersion=="agents.x-k8s.io/v1alpha1")]}{.kind}/{.metadata.name} {end}'); do
      kubectl -n cma patch "$object" --type=json -p '[{"op":"replace","path":"/metadata/ownerReferences/0/apiVersion","value":"agents.x-k8s.io/v1beta1"}]'
    done
    ```

    Jika kebijakan admission menolak pengeditan Secret, [keluarkan Secret dari loop](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#secrets-refused).
  </Step>
</Steps>

Kemudian, [periksa migrasi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#check-the-result).

#### Jika kebijakan admission menolak pengeditan Secret

Hilangkan `secrets,` dari loop di langkah 6. Kemudian, setiap kali sandbox dari sebelum perpindahan dihapus, hapus Secret yang namanya diawali `<sandbox-name>-nonce`. Jika tidak, sesinya tidak dapat memperoleh sandbox baru.

### Memulihkan klaster yang ditingkatkan lebih dulu

Jika klaster Anda mencapai 1.37.2-gke.1325000 sebelum Anda menyelesaikan perpindahan, tampilkan daftar versi API-nya:

```bash
kubectl api-versions | grep agents.x-k8s.io
```

Perbaikannya bergantung pada versi mana yang muncul:

* **Kedua versi:** [Perbaiki versi tersimpan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#failed-to-convert).
* **Hanya `v1beta1`:** [Instal ulang chart sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#no-matches-for-kind) untuk setiap environment yang [instalasinya masih menggunakan `v1alpha1`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path). Untuk yang lainnya, jalankan [langkah 6 dari perpindahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1).

Kemudian, [periksa migrasi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#check-the-result).

#### Memperbaiki versi tersimpan

Selama suatu jenis resource masih mencatat `v1alpha1`, tidak ada sandbox yang dimulai atau dilanjutkan, dan dispatcher mencatat `failed to convert object version`.

<Warning>
  Perbaikan ini dapat membuat setiap objek dari suatu jenis tidak dapat dibaca. Tanyakan kepada dukungan Google Cloud terlebih dahulu, kecuali langkah 4 dari perpindahan telah mem-patch setiap objek pada 1.36.3-gke.1767000 atau versi 1.36 yang lebih baru.
</Warning>

Untuk memperbaiki catatan tersebut, ikuti langkah-langkah berikut:

1. Jalankan [langkah 5 dari perpindahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1).
2. [Tampilkan daftar versi API](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#recover) hingga hanya `v1beta1` yang muncul.
3. Ikuti perbaikan untuk hasil tersebut.

#### Menginstal ulang chart sandbox

Jika GKE menghapus `v1alpha1` sebelum Anda mengalihkan sebuah environment, `helm upgrade` gagal dengan `no matches for kind "SandboxTemplate"`. Instal ulang hanya setelah klaster berhenti mencantumkan `v1alpha1`. Penuhi [persyaratan perpindahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1) dan, jika memungkinkan, lakukan uji coba terlebih dahulu di klaster staging.

Menginstal ulang menghapus riwayat Helm tetapi mempertahankan sandbox, volume, dan kebijakan jaringan. Tidak ada sesi yang mendapatkan sandbox hingga proses ini selesai.

<Steps>
  <Step title="Mengedit file values sandbox">
    Hapus `gke.sandboxAPIVersion` jika Anda mengaturnya. Pastikan bahwa `image.tag` atau `image.references` apa pun sesuai dengan rilis server Anda. Jangan ubah nilai `egress` atau `gke` lainnya, karena menginstal ulang tidak menghapus kebijakan lama.
  </Step>

  <Step title="Menginstal ulang chart">
    Jika Anda menggunakan Helm 4 dan pertama kali menginstal dari overlay Kustomize di arsip, tambahkan `--server-side=false` ke `helm install` pada langkah ini.

    Perintah-perintah ini menghapus riwayat Helm dan objek yang tidak dapat diperbarui oleh Helm. Kemudian, perintah tersebut menginstal ulang chart. Jalankan dari direktori teratas arsip rilis server Anda. Gunakan namespace, rilis Helm (juga di `name=cma`), file values, dan opsi `--set` milik environment tersebut:

    ```bash
    kubectl -n cma delete sandboxtemplates,sandboxwarmpools --all
    kubectl -n cma delete secret -l owner=helm,name=cma
    helm install cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    kubectl -n cma rollout restart deployment
    ```

    Jika instalasi gagal, jangan jalankan `helm uninstall`, yang menghapus kebijakan jaringan sandbox. Perbaiki penyebabnya dan ulangi langkah ini, dengan menambahkan `--force-conflicts` ke `helm install` jika hanya `.spec.replicas` yang berkonflik.
  </Step>

  <Step title="Memperbarui owner reference">
    Jalankan [langkah 6 dari perpindahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1).
  </Step>

  <Step title="Menghapus volume sisa">
    <Warning>
      Menghapus volume akan menghapus file-filenya secara permanen.
    </Warning>

    Sandbox yang dihapus sebelum langkah 3 meninggalkan volumenya. Bandingkan `kubectl -n cma get pvc` dengan `kubectl -n cma get sandboxes`. Hapus hanya volume `workspace-<sandbox-name>` yang sandbox-nya tidak tercantum.
  </Step>
</Steps>

### Memeriksa migrasi

Jika Anda sedang berada di tengah peningkatan Managed Agents yang di-host sendiri, selesaikan terlebih dahulu [Menjalankan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#start-the-new-release). Jalankan `helm upgrade`-nya untuk chart sandbox apa pun yang tidak Anda alihkan atau instal ulang.

Pastikan bahwa [sesi baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#run-a-session) dan sesi yang lebih lama masing-masing dapat menjalankan perintah. Jika tidak, baca log dispatcher dengan `kubectl -n cma logs deployment/cma-dispatcher`. Hapus pengecualian pemeliharaan apa pun hanya ketika keduanya berfungsi dan [tidak ada pemeriksaan versi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path) yang menunjukkan `v1alpha1`.

## Menghapus instalasi stack

Langkah-langkah ini menghapus namespace `cma` dan `cma-server` beserta semua isinya, termasuk Secret, volume `/workspace` milik sesi, dan database apa pun. Langkah-langkah ini tidak menyentuh database di luar namespace tersebut. Sebelum Anda mulai, simpan apa yang Anda perlukan:

* [Salin file yang Anda perlukan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files), lalu kembali ke halaman ini. Setiap sesi kehilangan file-filenya, berapa pun usianya.
* Untuk menggunakan database luar lagi, salin kata sandinya, kunci enkripsi, dan kunci sebelumnya apa pun di `CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING`. Semuanya ada di Secret `cma-server-db` dan `cma-server-keys`. Jika file values server Anda memiliki `earlierNames: true`, temukan nama Secret tersebut di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).

Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya secara permanen.

Hapus sandbox sebelum Anda menghapus instalasi chart. `helm uninstall` tidak menghentikan sandbox yang dibuat oleh dispatcher untuk sesi, dan sandbox tersebut kehilangan akses jaringannya.

Jika reclaim policy storage class Anda adalah `Retain`, disk di balik volume yang dihapus tetap ada hingga Anda menghapusnya.

<Steps>
  <Step title="Menghentikan dispatcher dan menghapus sandbox">
    ```bash
    kubectl -n cma scale deployment/cma-dispatcher --replicas=0
    kubectl -n cma delete sandboxwarmpools --all
    kubectl -n cma delete sandboxclaims --all
    ```

    Di GKE, jalankan juga perintah ini:

    ```bash
    kubectl -n cma delete sandboxes --all
    ```
  </Step>

  <Step title="Menunggu hingga sandbox hilang">
    Ulangi perintah ini hingga sandbox, pod-nya, dan volume-nya hilang:

    ```bash
    kubectl -n cma get sandboxes,pods,pvc
    ```

    Pod `cma-egress` apa pun tetap ada hingga langkah berikutnya.
  </Step>

  <Step title="Menghapus instalasi chart dan menghapus namespace">
    ```bash
    helm uninstall cma --namespace cma
    helm uninstall cma-server --namespace cma-server
    kubectl delete namespace cma cma-server
    ```
  </Step>
</Steps>

## Langkah selanjutnya

* **Meningkatkan:** [Meningkatkan Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) berisi perintah-perintah `helm upgrade`.
* **Mengubah nilai chart lainnya:** Lihat komentar di `kubernetes/server/chart/values.yaml` untuk server dan `kubernetes/chart/values.yaml` untuk sandbox.
* **Memanggil API dari kode Anda:** Lihat [Memanggil API pada server yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api).
* **Bekerja di browser:** Lihat [Gunakan konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console).
