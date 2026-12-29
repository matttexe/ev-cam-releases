# ev-cam-releases

Hospeda as versões do app **E.V.** (TV Box / câmera). O app lê o `version.json`
para saber se há versão nova, baixa o APK por HTTPS, confere o sha256 e instala.

- `version.json`: versão mais recente (versionCode, versionName, apkUrl, sha256).
- `ev-<versionCode>.apk`: o APK assinado dessa versão.

O código-fonte é privado; aqui ficam só os binários de distribuição.
