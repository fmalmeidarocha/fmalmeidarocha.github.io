# Como editar e publicar o site

O site são só 2 ficheiros nesta pasta:
- `index.html`: a página toda (textos, links, cores)
- `foto.jpg`: a tua foto

## 1. Editar com uma IA grátis (ChatGPT, Gemini, Claude…)

1. Abre o `index.html` com o Bloco de Notas, seleciona tudo (Ctrl+A) e copia (Ctrl+C).
2. Cola na IA com um pedido deste género:

> Este é o HTML do meu site. Faz esta alteração: **[por ex.: acrescenta um emprego novo como Data Analyst na empresa X, de março de 2027 até hoje, com estas tarefas: …]**. Mantém o design e devolve o ficheiro completo, sem cortar nada.

3. Copia a resposta, cola no Bloco de Notas por cima de tudo e guarda (Ctrl+S).
4. Abre o `index.html` com duplo clique para ver como ficou antes de publicar.

Para mudanças pequenas (corrigir uma data ou um link), podes editar diretamente no Bloco de Notas. Cada parte tem um comentário em maiúsculas a indicar onde está (`TÍTULO`, `TEXTO DE APRESENTAÇÃO`, `EMAIL`, `BOTÕES`).

## 2. Publicar (grátis)

**Opção mais fácil: Netlify Drop**
1. Vai a https://app.netlify.com/drop e cria conta.
2. Arrasta a pasta `pagina-simples` inteira para a página.
3. Ficas logo com um link `algo.netlify.app`. Em *Site configuration*, podes mudar o nome ou ligar o teu domínio.
4. Para atualizar depois: no site, abre *Deploys* e arrasta outra vez a pasta.

**Alternativa: Cloudflare Pages** (https://pages.cloudflare.com). Também tem a opção de arrastar e largar a pasta (*Upload assets*) e é grátis.

## 3. Desligar o WordPress

Quando o novo site estiver no ar e com o teu domínio, podes cancelar o alojamento do WordPress. O backup fica em `_backups/`.
