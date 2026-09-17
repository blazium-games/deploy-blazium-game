# Deploy Blazium Game Action

> **Deprecated (Steam and itch.io only).** Use [blazium-cli](https://github.com/blazium-games/blazium-cli) `deploy steam` / `deploy itch` instead of `deploy-steam.yml` and `deploy-itchio.yml`. Docker / Play / iOS / macOS workflows in this repo are unchanged.

Reusable Action that deploys a Blazium game. This action deploys a game already built using [blazium-engine/export-blazium-game](https://github.com/blazium-engine/export-blazium-game). The resulting build needs to be uploaded as an artifact.

This action can deploy to:
- Docker Registry
- itch.io
- Play Store
- iOS App Store
- macOS App Store
- Steam

For instructions on how to generate the secrets, go to the [blazium-engine/export-blazium-game](https://github.com/blazium-engine/export-blazium-game) repo.

## Usage

- Docker Deploy:

```yml
deploy-docker:
    uses: blazium-engine/deploy-blazium-game/.github/workflows/deploy-docker.yml@master
    with:
        artifact-name: Web
        docker-registry: registry.digitalocean.com
        registry-path: org-name/image-name
    secrets:
        docker-username: ${{ secrets.DOCKER_USERNAME }}
        docker-token: ${{ secrets.DOCKER_TOKEN }}
```

- Itchio Deploy (deprecated reusable workflow): use `blazium-cli deploy itch push` instead of `deploy-itchio.yml`.

```text
blazium-cli deploy itch push ./build --target user/game:windows
```

Credentials: `BLAZIUM_BUTLER_API_KEY` or `blazium-cli deploy itch login`. Do not download broth butler.

- Android Deploy:

```yml
deploy-android:
    uses: blazium-engine/deploy-blazium-game/.github/workflows/deploy-android.yml@master
    with:
        artifact-name: Android
        android-package: com.example.game
        game-name: GameName
    secrets:
        service-account-json-base64: ${{ secrets.SERVICE_ACCOUNT_JSON_BASE64 }}
```

- iOS Deploy:

```yml
deploy-ios:
    uses: blazium-engine/deploy-blazium-game/.github/workflows/deploy-ios.yml@master
    with:
        artifact-name: iOS-apple-store
        game-name: GameName
    secrets:
        apple-id: ${{ secrets.APPLE_ID }}
        app-specific-password: ${{ secrets.APP_SPECIFIC_PASSWORD }}
```

- macOS Deploy:

```yml
deploy-macos:
    uses: blazium-engine/deploy-blazium-game/.github/workflows/deploy-macos.yml@master
    with:
        artifact-name: macOS
        game-name: GameName
        macos-package: com.example.game
    secrets:
        apple-id: ${{ secrets.APPLE_ID }}
        apple-team-id: ${{ secrets.APPLE_TEAM_ID }}
        app-specific-password: ${{ secrets.APP_SPECIFIC_PASSWORD }}
        deploy-certificate-base64: ${{ secrets.BUILD_CERTIFICATE_BASE64 }}
        install-certificate-base64: ${{ secrets.INSTALL_CERTIFICATE_BASE64 }}
        p12-password: ${{ secrets.P12_PASSWORD }}
        deploy-provisioning-profile-mac-base64: ${{ secrets.DEPLOY_PROVISION_PROFILE_MAC_BASE64 }}
        keychain-password: ${{ secrets.KEYCHAIN_PASSWORD }}
```

- Steam Deploy (deprecated reusable workflow): use `blazium-cli deploy steam upload` instead of `deploy-steam.yml`. Do not use steamguard-cli or `get_totp.js`.

```text
blazium-cli deploy steam upload
```

Credentials: `BLAZIUM_STEAM_USERNAME`, `BLAZIUM_STEAM_PASSWORD`, `BLAZIUM_STEAM_SHARED_SECRET` (or `blazium-deploy.yml`).
