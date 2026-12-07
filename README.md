# SMARTCOM RJ — Site

Site estático pronto para publicar no Netlify e versionar no GitHub.

## Arquivos
- `index.html`: página principal do site.
- `netlify.toml`: configuração de publicação do Netlify (publica a raiz do projeto).

## Publicar pelo GitHub + Netlify
1. Crie um repositório no GitHub.
2. Envie os arquivos desta pasta para a raiz do repositório (`index.html`, `netlify.toml` e este README).
3. No Netlify, escolha **Add new project / Import an existing project** e conecte o repositório GitHub.
4. Configure **Build command** vazio e **Publish directory** como `.` (ponto).
5. Publique. A cada `git push` na branch conectada, o Netlify fará uma nova publicação automaticamente.

## Usar domínio .com.br
1. Registre o domínio desejado no Registro.br.
2. No painel do site no Netlify, abra **Domain management** e adicione o domínio como domínio personalizado.
3. Siga exatamente as instruções de DNS exibidas pelo Netlify. Não altere os registros antes de conferir os valores indicados para o seu site.
4. Aguarde a propagação do DNS e a emissão automática do certificado HTTPS pelo Netlify.

## Atualizar o site
Edite `index.html`, salve e envie as alterações ao mesmo repositório GitHub. O Netlify publica a versão nova automaticamente.

## Observação
O site usa bibliotecas e fontes carregadas por CDN (Tailwind, Font Awesome e Google Fonts), portanto precisa de conexão com a internet para carregar esses recursos. Não é necessário executar uma etapa de build.
