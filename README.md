# Atelix app — build público do Android

Este repositório contém **apenas o workflow de build**. O código do app continua privado em
[`marcosviniciuscl/atelix-app`](https://github.com/marcosviniciuscl/atelix-app).

O GitHub Actions baixa o repositório privado em tempo de execução, compila o APK e publica o
arquivo em **Releases** deste repositório.

## Como gerar um APK

1. Abra **Actions** › **APK Android** › **Run workflow**.
2. Escolha:
   - `ref`: branch ou tag do app privado (padrão `main`);
   - `demo`: marque para gerar com dados simulados, sem API;
   - `api_url`: opcional, para sobrescrever a URL da API;
   - `tenant_slug`: opcional, para trocar o ateliê exibido antes do login.
3. No fim, o APK estará em **Releases** e também em **Artifacts** da execução.

## Configuração já aplicada

- **Segredo obrigatório** `APP_DEPLOY_KEY`: deploy key **somente leitura** do repositório privado.
- **Variáveis**:
  - `API_URL`: `https://api-atelix.appeasy.duckdns.org/api/v1`
  - `SITE_URL`: `https://atelix.appeasy.duckdns.org`
  - `TENANT_SLUG`: `atelie133`
  - `EAS_PROJECT_ID`: `80497c8c-8289-4453-9119-b9e5cd0fdc60`

## Segredos opcionais

Sem eles o build funciona, mas o APK é assinado com a chave de teste (para atualizar por cima é
preciso desinstalar a versão anterior).

- `ANDROID_KEYSTORE_BASE64`: keystore em base64;
- `ANDROID_KEYSTORE_PASSWORD`;
- `ANDROID_KEY_ALIAS`;
- `ANDROID_KEY_PASSWORD`.

Para usar a mesma chave dos APKs anteriores, use a pasta `credentials/` do build local. **Nunca**
commite a keystore.

## Variáveis opcionais

- `GOOGLE_ANDROID_CLIENT_ID` e `GOOGLE_WEB_CLIENT_ID`: login com Google no app (hoje a API está
  com `google:null`, então o botão não aparece).
- `GOOGLE_SERVICES_JSON`: só é necessário se o `google-services.json` sair do repositório privado.

## Problemas comuns

- Se o job falhar sem nenhuma etapa com `The job was not started because your account is
  locked due to a billing issue`, regularize a cobrança em
  <https://github.com/settings/billing>. O repositório público tem Actions grátis, mas a
  execução fica bloqueada enquanto a conta estiver travada.
- Enquanto o Actions não voltar, o build local no repositório privado continua funcionando:
  `npm run release:android` (ou `npm run build:android` para só gerar o APK).

## Segurança

- O código-fonte não é publicado, mas o APK é baixável e pode ser descompilado.
- O workflow e os logs são públicos; não imprima segredos.
- Use `workflow_dispatch`; não troque para `pull_request_target`.
