# Loja Zero Dois — catálogo público

Catálogo independente de aplicativos e jogos Android. Não é a Google Play, não é afiliado ao Google e não representa a loja oficial de nenhum aplicativo listado. O projeto não afirma que itens experimentais foram testados em aparelhos reais.

## App Android da Loja Zero Dois

A página principal inclui um botão para baixar a versão **1.2.0** pelo endereço relativo `./Loja-Zero-Dois.apk` (arquivo esperado na raiz publicada do site). O app é **experimental**: foi compilado, mas **não foi testado em aparelho Android**; instalação, compatibilidade e funcionamento real não estão confirmados. O Android ainda exige confirmação para instalar. O APK não é incorporado nem publicado por estas alterações; o link só poderá baixar o arquivo quando ele for publicado separadamente nesse endereço.

## Formato e compatibilidade

`catalog.json` mantém `schema: 1` e a lista `apps`. Os campos obrigatórios já consumidos pelo app são `id`, `name`, `description`, `version`, `apk_url`, `sha256` e `size_bytes`. `category`, `source_url` e `fdroid_url` são campos opcionais lidos pela versão atual do app da Loja Zero Dois. Os novos campos descritivos abaixo são metadados adicionais; versões antigas do app os ignoram:

- `developer`, `package_name`, `license`, `license_url`;
- `website_url`, `source_code_url`, `minimum_android`;
- `declared_permissions` (permissões declaradas no manifesto do APK, não uma auditoria comportamental);
- `icon_url`, `screenshots`, `metadata_sources`.

Links são HTTPS e apontam para páginas dos respectivos projetos/repositórios. Campos sem evidência suficiente ficam explicitamente vazios ou descritos como não verificados; não inferimos licença, autoria ou testes. `category` é uma classificação editorial da Loja Zero Dois, não uma categoria oficial atribuída pelo F-Droid. Quando disponíveis, ícones e até três capturas por app de terceiros usam URLs de imagens publicadas nas páginas oficiais do F-Droid e permanecem hospedados em `f-droid.org`; não baixamos nem redistribuímos esses arquivos no repositório. O navegador do visitante os solicita diretamente ao F-Droid ao exibir a página, sem enviar cabeçalho Referer. O F-Droid não fornece capturas na página do DroidFish; seus campos de imagem ficam vazios. Não foi confirmada imagem-fonte oficial/autorizada para os dois experimentais, então `icon_url` e `screenshots` também ficam vazios.

## Itens e proveniência

- **Launcher Zero Dois** e **Cristais 02** são experimentais. Os APKs listados declaram Android 6.0 (API 23) como mínimo e nenhuma permissão no manifesto inspecionado. A autoria não foi confirmada por fonte independente; não há licença pública verificada. Os hashes e tamanhos no JSON correspondem aos APKs das releases indicadas.
- **Unciv 5.0.3 (build 1288)** é uma distribuição mantida pelo F-Droid, não um lançamento assinado pelo desenvolvedor original. A página oficial do F-Droid informa Android 5.0+ (API 21), licença MPL-2.0 para o código e permissões. A página do projeto explica que recursos de mídia têm licenças variadas. O APK foi obtido pelo repositório oficial do F-Droid; tamanho e SHA-256 foram calculados localmente. A verificação local validou a assinatura dos atributos CMS do esquema v1; os esquemas v2/v3 estão presentes. Não foi executada uma verificação completa de APK com `apksigner` nem reprodução do build. Isso não substitui auditoria de código, análise de comportamento ou garantia de segurança.

Fontes clicáveis constam em `metadata_sources`, `source_url`, `fdroid_url`, `website_url` e `license_url` de cada item. Para Unciv: [página F-Droid](https://f-droid.org/en/packages/com.unciv.app/), [repositório oficial](https://github.com/yairm210/Unciv) e [site do projeto](https://yairm210.github.io/Unciv/).

## Segurança e limitações

O app verifica tamanho e SHA-256 antes de abrir o instalador Android. Isso detecta divergência em relação ao catálogo, mas **não prova que o publicador do catálogo é confiável** nem que o APK é benigno. O sistema Android ainda decide se aceita assinatura, pacote e instalação; a instalação só ocorre após confirmação da pessoa usuária. Examine as fontes e permissões antes de instalar. Nenhum item foi instalado ou testado por esta atualização.

Não publique certificados, keystores, senhas, tokens ou dados privados neste repositório. Alterações locais neste trabalho não foram publicadas.
