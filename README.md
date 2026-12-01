# MultiHunt BETA

Este repositório público distribui versões **de teste** do MultiHunt. Instale apenas se quiser testar recursos em desenvolvimento.

- As Releases `windows-vX.Y.Z.R` contêm o executável Windows BETA, o pacote de atualização e `manifest.json`. O app Windows BETA consulta essas Releases ao abrir.
- As Releases `linux-vX.Y.Z.R` contêm o pacote Linux BETA, o pacote de atualização e `manifest.json`. O app Linux BETA atualiza o pacote do aplicativo por esse canal; mudanças no programa base exigem reinstalar o ZIP Linux.
- As Releases `android-vX.Y.Z.R` contêm o APK BETA e `manifest.json`. O Android BETA é um aplicativo separado (`br.multihunt.app.beta`) e consulta somente essas Releases.
- O aplicativo BETA mostra **BETA** no nome e na interface. Seus dados locais são separados da instalação Windows estável.
- Este repositório não chama o webhook de versões do site e não publica no repositório de produção.
- A publicação para todos os usuários ocorre somente após autorização expressa do responsável, por um processo separado em `andredille/multihunt-releases`.

## Numeração

A quarta parte é a revisão de teste: `1.2.27.1`, `1.2.27.2` etc. A versão aprovada só vai para produção após autorização expressa, como `1.2.27`; o ciclo beta seguinte começa em `1.2.28.1`. O primeiro BETA `1.2.27` não reconhece quatro partes, por isso a passagem para `1.2.27.1` exige uma instalação manual uma vez.

## Assinatura do Android

Antes da primeira publicação Android BETA, configure os quatro segredos de Actions: `MULTIHUNT_BETA_KEYSTORE_BASE64`, `MULTIHUNT_BETA_KEYSTORE_PASSWORD`, `MULTIHUNT_BETA_KEY_PASSWORD` e `MULTIHUNT_BETA_KEY_ALIAS`. Preserve a mesma chave entre versões; caso contrário, o Android não instalará uma beta sobre outra.

## Linux

O ZIP Linux feito no Windows pode perder permissões de execução. Após extrair, execute `chmod 755 multihunt chrome_crashpad_handler`, `sudo chown root:root chrome-sandbox` e `sudo chmod 4755 chrome-sandbox` na pasta extraída. Feche a instalação que já estiver aberta antes de iniciar o BETA, pois a licença aceita uma sessão ativa por conta.

Os arquivos beta são públicos para download. Não inclua credenciais ou dados de contas nas Releases.
