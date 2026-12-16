# Apex OS — Derleme Deposu (kod adı, taslak)

Bu depo, GitHub Actions ile Apex OS imajını derler ve imzalar. ISO'yu BU DEPO üretmez; önce imaj, sonra ISO.
**Bu dosyalar test edilmedi.** Hata çıkarsa Actions günlüğünü yapıştırın.

## 1. Depoyu kur
1. github.com'da ücretsiz hesap aç, **public** bir depo oluştur: `apex-os`.
2. Bu klasördeki tüm dosyaları (gizli `.github` klasörü dahil) depoya yükle.

## 2. İmzalama anahtarı (bir kez)
1. Bilgisayarında (veya GitHub Codespaces'te) cosign kur ve çalıştır: `cosign generate-key-pair`
2. Oluşan `cosign.pub` dosyasını deponun ana dizinine yükle.
3. `cosign.key` içeriğini GitHub > Settings > Secrets and variables > Actions > **SIGNING_SECRET** olarak ekle.
4. `cosign.key` dosyasını ASLA depoya yükleme.

## 3. Derle
GitHub > Actions sekmesi > "bluebuild" iş akışı çalışır (veya "Run workflow"). Başarılı olursa imaj
`ghcr.io/<kullanici-adin>/apex-os` adresinde görünür. Packages ayarından "public" yap.

## 4. Önce sanal makinede dene (gerçek bilgisayara değil)
Fedora Atomic/Kinoite/Bazzite kurulu bir SANAL MAKİNEDE:
`rpm-ostree rebase ostree-unverified-registry:ghcr.io/<kullanici-adin>/apex-os:latest`
Yeniden başlat. Çalışırsa imzalı sürüme geç:
`rpm-ostree rebase ostree-image-signed:docker://ghcr.io/<kullanici-adin>/apex-os:latest`

## 5. ISO (DOĞRULANMADI)
BlueBuild aracında `bluebuild generate-iso` komutu bulunduğunu biliyorum ama kullanım ayrıntısını bu
taslakta doğrulamadım: https://blue-build.org adresindeki ISO belgesine bakın. Podman ve bol disk gerekir.

## Bilinen eksikler
- NVIDIA: şimdilik NVIDIA'sız taban. Pascal (GTX 1050) için 580 eski dal akışı sonraki adım.
- Marka: Fedora logoları yerine genel logolar, özgün tema ve "Apex" adı için marka taraması.
- Waydroid, Secure Boot + MOK sihirbazı, ilk açılış sihirbazı: henüz yok.
