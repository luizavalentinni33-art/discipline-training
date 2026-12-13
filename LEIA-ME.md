# Discipline & Training: como publicar

Esta pasta é o app completo. Não precisa instalar nada nem compilar.

## 1. Colocar no ar (grátis)

**Netlify (mais fácil)**
1. Crie uma conta em netlify.com.
2. Em "Add new site > Deploy manually", arraste esta pasta inteira.
3. Você recebe um endereço https (pode trocar o nome do site nas configurações).

Também funciona em Cloudflare Pages e GitHub Pages: basta enviar estes arquivos.

## 2. Testar no celular
Abra o endereço no Chrome do Android e toque em "Instalar app" ou em "Adicionar à tela inicial". Depois de aberto uma vez, o app funciona sem internet.

## 3. Antes de ir para a Play Store
- A política de privacidade (`privacidade.html`) já está preenchida com seu nome, e-mail e a data de 11/12/2026. Releia o texto com atenção. Se publicar em outra data ou mudar algo no app, atualize a data.
- O app usa as fontes do próprio aparelho e não depende de nenhum serviço externo.
- Sempre que alterar algum arquivo, mude o número de `CACHE` em `sw.js` (por exemplo, de v2 para v3), para os aparelhos pegarem a versão nova.

## 4. Gerar o app Android
1. Acesse pwabuilder.com, cole o endereço do seu site e clique em "Package for stores > Android".
2. Preencha nome, identificador do pacote (por exemplo, com.seunome.disciplinetraining) e versão.
3. Baixe o pacote. Guarde o arquivo de chave (keystore) e a senha em lugar seguro: sem eles você não consegue atualizar o app depois.
4. O pacote traz um arquivo `assetlinks.json`. Publique-o no seu site em `/.well-known/assetlinks.json`. Isso remove a barra de endereço do navegador dentro do app.

## 5. Publicar na Google Play
1. Crie a conta em play.google.com/console (taxa única de cerca de US$ 25 e verificação de identidade).
2. Crie o app e envie o arquivo `.aab`.
3. Preencha a ficha: descrição em português, ícone de 512x512 (use `icons/icon-512.png`), imagem de destaque de 1024x500 e pelo menos 2 capturas de tela do celular.
4. Informe o endereço da política de privacidade (`https://seu-site/privacidade.html`).
5. Responda os formulários de classificação de conteúdo e de segurança dos dados. O app não coleta dados, e o preenchimento deve refletir isso.
6. Contas pessoais novas costumam precisar de um teste fechado com testadores antes da publicação. Confira as exigências atuais no próprio Play Console.
