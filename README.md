# deploy-workflows

Appouse projeleri için ortak **build → registry push → Coolify deploy** zinciri.
Build sunucuda değil GitHub Actions'ta yapılır; Coolify hazır image'ı çeker
(deploy süresi dakikalar yerine ~30-60 saniye, sunucuda build yükü sıfır).

## Bir projeyi bağlama (4 adım)

### 1. Repoya çağrı workflow'u ekle — `.github/workflows/deploy.yml`

```yaml
name: Build & Deploy

on:
  push:
    branches: [main]        # projenin deploy branch'i
  workflow_dispatch:

jobs:
  deploy:
    uses: appouse/deploy-workflows/.github/workflows/coolify-deploy.yml@main
    with:
      image_name: registry.appouse.services/<proje-adi>
      coolify_app_uuid: <coolify-uygulama-uuid>
      coolify_url: http://<coolify-sunucu>:8000  # Coolify API adresi
      dockerfile: <Dockerfile yolu>              # varsayılan: Dockerfile
    secrets:
      REGISTRY_USERNAME: ${{ secrets.REGISTRY_USERNAME }}
      REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_TOKEN }}
```

### 2. Repo secret'larını ayarla

```bash
gh secret set REGISTRY_USERNAME -R <org/repo> -b "<registry kullanıcı>"
gh secret set REGISTRY_PASSWORD -R <org/repo> -b "<registry şifre>"
gh secret set COOLIFY_TOKEN     -R <org/repo> -b "<coolify api token>"
```

- Registry bilgileri: Coolify → `docker-registry` servisi → env değişkenleri
  (`SERVICE_USER_REGISTRY` / `SERVICE_PASSWORD_REGISTRY`).
- Coolify token: Coolify UI → Keys & Tokens → API tokens → yalnızca
  **deploy** yetkisiyle oluştur.

### 3. Coolify uygulamasını image moduna geçir

Uygulama halihazırda git'ten build ediyorsa **Docker Image** moduna çevrilmeli:
`build_pack = dockerimage`, `docker_registry_image_name = registry.appouse.services/<proje-adi>`,
`docker_registry_image_tag = latest`. (API bu geçişi kabul etmiyorsa coolify-db'de
`applications` tablosunda ilgili satır güncellenir — env/domain/uuid korunur.)

### 4. İlk çalıştırma

İlk image push'u **Coolify'ı image moduna geçirmeden ÖNCE** tamamlanmalı
(yoksa deploy çekecek image bulamaz). Sıra: workflow'u pushla → Actions'ın
bitmesini bekle → Coolify'ı `dockerimage`'a çevir → deploy.

## Notlar

- `COOLIFY_TOKEN` verilmezse workflow yalnızca build+push yapar, deploy tetiklemez.
- Image her push'ta `latest` ve commit SHA olmak üzere iki etiketle basılır —
  geri dönüş için `docker_registry_image_tag`'i eski SHA'ya çevirip deploy etmek yeterli.
- Layer cache GitHub Actions cache'inde tutulur (`type=gha`); ardışık build'ler hızlanır.
- Referans uygulama: `xwork1/NotchService` (.NET 9, özel NuGet vendor feed dahil).
