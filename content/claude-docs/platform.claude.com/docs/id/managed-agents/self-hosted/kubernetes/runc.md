---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes/runc
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 583fb240b831ec68b8686f36d608db0e416de63a911381ba4d7c556355a84ef3
---

---
title: Menjalankan sandbox di bawah runc
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes/runc
description: Siapkan sandbox sebagai container biasa pada node Kubernetes yang tidak dapat menjalankan gVisor atau Kata.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Di Kubernetes, Claude Managed Agents yang di-host sendiri menggunakan “sandboxed runtime” (runtime dalam sandbox), yaitu gVisor atau Kata, untuk memisahkan perintah agen dari kernel node. Anthropic merekomendasikan agar Anda menggunakan salah satunya. Jika node Anda tidak dapat menjalankan keduanya, Anda dapat menjalankan sandbox di bawah `runc`, runtime container standar.

## Sebelum Anda memulai

<Warning>
  Di bawah `runc`, perintah agen berbagi kernel node. Celah pada kernel tersebut dapat memberi agen kendali atas node dan setiap pod di dalamnya.
</Warning>

Untuk menjalankan sandbox di bawah `runc`, Anda memerlukan hal-hal berikut:

* **Cluster di luar Google Kubernetes Engine (GKE):** Selain runtime dalam sandbox, cluster tersebut harus memenuhi [persyaratan untuk cluster lain](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#other-clusters).
* **Node khusus untuk sandbox:** Jangan jalankan workload lain di node tersebut.
* **File values sandbox Anda:** `platform`-nya harus `eks`, `aks`, atau `generic`. Untuk instalasi pertama, ikuti [Menginstal stack](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#install-the-stack) hingga Anda menyimpan `cma-values.yaml`. Berhenti sebelum `helm install` terakhir.

## Menyiapkan `runc`

Sebuah RuntimeClass Kubernetes memilih runtime sekaligus node untuk pod sandbox. Untuk membuat RuntimeClass untuk `runc` dan menggunakannya, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Cadangkan node sandbox">
    Berikan setiap node sandbox label `cma.anthropic.com/sandbox-node=true` dan taint `cma.anthropic.com/sandbox-node=true:NoSchedule`, yang menjauhkan pod lain dari node tersebut.
  </Step>

  <Step title="Buat RuntimeClass">
    Simpan definisi ini sebagai `runc.yaml` dan jalankan `kubectl apply -f runc.yaml`. Pertahankan blok `scheduling`, karena tanpa blok tersebut sandbox dapat berjalan berdampingan dengan workload Anda yang lain.

    ```yaml
    apiVersion: node.k8s.io/v1
    kind: RuntimeClass
    metadata:
      name: runc
    handler: runc
    scheduling:
      nodeSelector:
        cma.anthropic.com/sandbox-node: "true"
      tolerations:
        - key: cma.anthropic.com/sandbox-node
          operator: Equal
          value: "true"
          effect: NoSchedule
    ```
  </Step>

  <Step title="Sebutkan class di file values sandbox">
    Tambahkan values ini ke `cma-values.yaml`. Di Amazon EKS, `create: false` mencegah chart membuat class-nya sendiri.

    ```yaml
    runtimeClass:
      name: runc
      create: false
    ```
  </Step>

  <Step title="Instal atau perbarui chart sandbox">
    Pada instalasi Amazon EKS yang sudah ada, langkah ini menghapus class `gvisor`, jadi tunggu hingga Anda selesai dengan sesi yang menggunakannya. Jalankan perintah ini dari direktori teratas arsip untuk rilis server Anda. Untuk instalasi pertama, ganti `upgrade` dengan `install`.

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

## Memeriksa hasilnya

[Jalankan sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#run-a-session) agar sebuah sandbox dimulai. Kemudian, tampilkan daftar RuntimeClass dan pod sandbox:

```bash
kubectl get runtimeclass runc
kubectl -n cma get pods -l anthropic.com/role=sandbox \
  -o custom-columns=NAME:.metadata.name,RUNTIME:.spec.runtimeClassName,NODE:.spec.nodeName
```

Perintah pertama menampilkan `runc` sebagai handler. Perintah kedua menampilkan pod sesi dengan `runc` di bawah `RUNTIME` dan salah satu node sandbox Anda di bawah `NODE`.

## Mengarsipkan sesi setelah Anda beralih dari `runc`

Setelah Anda beralih ke gVisor atau Kata, sesi-sesi sebelumnya masih berjalan di bawah `runc`. Untuk mengakhirinya, salin file apa pun yang Anda perlukan dan arsipkan sesi tersebut, yang akan [menghapus volume `/workspace` miliknya](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Deploy di Kubernetes" icon="cube" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#put-tls-in-front-of-the-server">
    Tempatkan TLS di depan server dan batasi apa yang dapat dijangkau oleh sandbox.
  </Card>
</CardGroup>
