# Guia para agentes — fonte_negra_tabletop

Ferramentas web para uma mesa de RPG (tema Persona 5). São **páginas HTML estáticas, sem build**, publicadas no GitHub Pages
(`https://gabrielbgoncalves.github.io/fonte_negra_tabletop/`) e sincronizadas em tempo real pelo **Firebase Realtime Database**.

Documentação complementar: [`docs/DEPLOY.md`](docs/DEPLOY.md) (publicação e configuração do Firebase) e [`docs/HISTORICO.md`](docs/HISTORICO.md) (o que já foi feito e por quê).

Idioma: código, comentários, textos de interface e mensagens de commit em **português**.

## Estrutura

| Arquivo | Função | Nó no banco |
|---|---|---|
| `index.html` | Hub e tela de login; as ferramentas abrem em guias (iframes da mesma origem) | — |
| `combat_traker.html` | Iniciativa e combate | `combat_tracker` |
| `conversor.html` | Conversor de fichas | `conversor` |
| `metaverso.html` | Cinco módulos numa página só (substitui no hub o Projetor, o Mapa Tático e o Mapa da cidade). **Mapa**: camadas (mapa-múndi e sub-mapas) com fundo por camada (preset ou imagem em `fundos/{camada}`, com ajuste, brilho etc.), pontos com tipo, disponibilidade (dias, períodos e climas), pontos de interesse e dados de confidant; rotas entre pontos; pontos ocultos ficam em `ocultos` (só o Mestre lê) e mudam de nó ao ocultar. Calendário (data, período e clima) e prazos são do Mestre; anotações são criadas pelos jogadores, que também marcam como feitas (apagar é do Mestre). Zoom, arraste, filtro, busca, camada aberta e som ficam só no navegador. Na primeira abertura do Mestre com o mapa vazio, importa locais, notas e data do `map_total` (ou cria o mapa de exemplo). Um ponto pode ter investigação e masmorra próprias: o Mestre as ativa e todos vão para elas. Backup em JSON de `mapa`, `investigacao`, `dungeon` e `hud`. **Projeção**: o mesmo nó e as mesmas regras do `projetor.html` (ver abaixo); o jogador vê só o quadro, sem as molduras azuis, ocupando a janela. Os overlays são as fichas do HUD eRPG (o id do overlay é o id da ficha; link e nome vêm da ficha, e o navegador do Mestre mantém a cópia em `projetor/overlays` igual ao HUD, apagando overlays sem ficha). O Modo OBS (botão ou `metaverso.html#obs`, fundo transparente) e o Modo Imersão (fundo escuro e tela cheia do navegador; o iframe do hub tem `allow="fullscreen"`) deixam só a projeção, para Mestre e jogadores. **Investigação**: uma por contexto (`cenas/livre` ou `cenas/{id do ponto}`); `ativa` diz qual está aberta e os jogadores só leem essa. Cenário com pontos numerados e faixas de DT; o Mestre registra os testes, e o texto de cada faixa fica em `segredos` (só o Mestre lê) até o teste alcançar a DT, quando o navegador do Mestre o copia para `reveladas`. **Dungeon crawler** em 1ª pessoa, uma masmorra por contexto (`masmorras/livre` ou `masmorras/{id do ponto}`, com `ativa` como na investigação; jogadores só leem a ativa). Cada masmorra tem andares (grade, escadas ligadas por portal e inimigos com PV, movimento e iniciativa); escadas levam ao andar vizinho ou ao destino do portal, e com "puxar grupo" todos seguem (`viagem`). Combate por turnos: o Mestre monta a ordem por iniciativa, cada um anda até o limite de passos na sua vez (o jogador grava só o próprio `combate/progresso/p_{uid}`), com desfazer passo e reiniciar turno. O grupo são os jogadores atribuídos a uma ficha e com a página aberta (presença em `metaverso/online/{uid}/{conexão}`, apagada pelo servidor com `onDisconnect`); cada jogador grava o próprio avatar (andar, posição, direção e névoa por andar); portas, chaves, bolsa e registro têm regras restritas para jogadores; mapa, travar, patrulha e alerta são do Mestre, que também tem uma câmera livre e pode "ver como" um jogador. **HUD eRPG** (só o Mestre vê a aba e o monitor; o jogador vê os cartões só dentro da projeção): fichas com link de overlay (ou PV/PE manual) mostradas num monitor no topo; o Mestre atribui um jogador a cada ficha (`jogador` = uid; um jogador por ficha). Só jogadores atribuídos aparecem nas ferramentas (lista de visibilidade da projeção, contador de online, grupo do dungeon, lista da Loja), sempre com o nome da ficha. O fundo personalizado e o monitor aberto/fechado ficam só no navegador | `metaverso` (`online`, `mapa/{camadas,fundos,locais,ocultos,calendario,prazos,notas}`, `investigacao/{ativa,cenas/{ctx}/{cena,segredos,estado,reveladas}}`, `dungeon/{ativa,masmorras/{ctx}/{andares,meta,jogadores,chaves,bolsa,log,travado,patrulha,alerta,puxar,viagem,iniciativas,combate}}`, `hud/fichas`) e `projetor` |
| `grid_map.html` | Mapa tático (jogador). Fora do hub | `grid_map` |
| `teste_grid.html` | Mapa tático antigo (editor de grid, exporta XML). Fora do hub: substituído pelo dungeon do `metaverso.html` | `teste_grid` |
| `grim_rio_do_cora_o.html` | Progresso das dungeons | `grimorio_state` |
| `map_total.html` | Mapa da cidade, calendário e notas. Fora do hub: substituído pelo módulo Mapa do `metaverso.html`, que importa este nó na primeira abertura do Mestre | `map_total` |
| `sistema_de_confidentes.html` | Confidentes por jogador | `sistema_de_confidentes` |
| `velvet_room.html` | Calculadora de fusão | `velvet_room` |
| `suite_clinica.html` | Diagnóstico clínico e síntese alquímica, sincronizados entre a mesa. A campanha (paciente, doenças, receitas, ingredientes e pistas) só o Mestre grava, pelo Terminal do Mestre. A mesa (anotações do mapa corporal, hipótese de diagnóstico e diário de lotes) também é gravada pelos jogadores; apagar lotes é do Mestre. As dosagens da bancada ficam só no navegador. Exportação/importação em JSON. Na primeira abertura do Mestre com o banco vazio, a campanha antiga do `localStorage` (ou a padrão) é publicada | `suite_clinica` (`campanha`, `mesa`) |
| `cadastro_usuarios.html` | Cadastro de contas (só Mestre) | `usuarios`, `mestres`, `jogadores` |
| `cadastro_jogador.html` | Auto-cadastro aberto, só cria Jogadores (link no login do hub) | `usuarios`, `jogadores` |
| `loja.html` | Loja: o Mestre cadastra itens, preços e PR; o jogador compra com o próprio PR. A aba Jogadores e o histórico usam só os jogadores atribuídos a uma ficha do HUD eRPG, com o nome da ficha | `loja` (`itens`, `ajusteGlobal`, `pr`, `inventario`, `log`) |
| `dice.html` | Rolagem de dados. Solo fica só no navegador; na Disputa, Mestre e jogadores montam os competidores e rolam, e todos veem o resultado (jogadores só criam disputas; apagar o histórico é do Mestre) | `dice` (`participantes`, `disputas`) |
| `projetor.html` | Fora do hub: substituído pelo módulo Projeção do `metaverso.html`, que usa o mesmo nó e as mesmas regras. Projeção de imagem para a mesa. O Mestre projeta (imagem reduzida e gravada no banco), escolhe quem vê (Todos, Mestre ou Seletivo, com a lista de jogadores de `/usuarios`) e coloca overlays do eRPG como cartões arrastáveis (iframe de `erpg.app/sheet/overlay`, posição e tamanho em %) dentro da projeção, visíveis a quem pode ver a imagem. O Modo OBS deixa só a projeção em tela cheia. Jogadores só veem a imagem e os cartões; no Seletivo (ou no modo Mestre), quem não pode ver recebe um aviso de "projeção indisponível" no quadro e volta a ver a imagem sozinho quando o Mestre libera. As regras só deixam o jogador ler `projetor/imagem` se a visibilidade permitir | `projetor` (`visibilidade`, `imagem`, `overlays`) |
| `js/sessao.js` | Firebase, login, papel do usuário, cadastro de contas e helpers compartilhados | `mestres`, `jogadores`, `usuarios` |
| `js/topo.js` | Componente de usuário do cabeçalho do hub e do cadastro de jogador (nome, papel e botão de sair) | `usuarios/{uid}/nome` (cada conta lê o próprio) |
| `assets/css/layout.css` | Layout compartilhado: tokens de cor, fundo, cabeçalho `.topo` (hub e cadastro de jogador), `main.conteudo`, botões, campos, `.bloco`, abas e modal | — |
| `js/firebase-config.js` | **Placeholder** (`null`). No deploy, o workflow sobrescreve com a configuração real a partir dos secrets | — |
| `.github/workflows/deploy-pages.yml` | Deploy no GitHub Pages; gera o `firebase-config.js` com `.github/scripts/gerar-firebase-config.js` | — |
| `database.rules.json` | Regras do Realtime Database (a proteção real dos dados) | — |
| `firebase.json`, `.firebaserc` | Emuladores locais (projeto `demo-fonte-negra`) e caminho das regras para o CLI | — |
| `emulador/seed.js` | Cria as contas de teste no emulador | `mestres`, `jogadores` |

O Editor (`teste_grid`) e o Grid Map (`grid_map`) usam nós separados: o mapa do editor só chega aos jogadores quando o Mestre o carrega no Grid Map (colando o XML ou usando "Usar mapa do Editor"). No `grid_map`, as posições dos tokens gravadas no banco têm precedência sobre as do XML.

Todas as páginas, exceto `map_total.html` (que mantém o visual próprio de HUD), seguem o layout da `loja.html`: `assets/css/layout.css` e o conteúdo em `<main class="conteudo">`. **As páginas internas não têm cabeçalho próprio** (sem link "‹ Hub", título ou usuário): elas sempre abrem dentro de uma guia do hub, que mostra o nome, o papel e o Sair. Só o `index.html` e o `cadastro_jogador.html` (aberto antes do login) usam o cabeçalho `.topo` com `js/topo.js`. Se uma página precisar de controles no topo (ex.: o saldo da loja, o Modo OBS do projetor), mantenha só eles, sem título. Nas páginas com Tailwind, as regras de controles do `layout.css` têm o prefixo `body` para vencer o preflight.

Cada página tem o CSS e o JS específicos embutidos (`<style>` e `<script>` no próprio arquivo). As dependências vêm de CDN: Firebase compat 10.8.0, Tailwind Play CDN 3.4.17 em algumas páginas, Google Fonts e Font Awesome. Não existe `package.json` nem bundler. Não adicione um sem combinar com o usuário.

## Arquitetura de sessão e acesso

- `js/sessao.js` inicializa o Firebase e expõe `window.RPG`:
  - `RPG.db.ref(caminho)` aceita `.on`, `.off`, `.once`, `.set`, `.remove` e `.onDisconnect()` (com `.set`, `.remove` e `.cancel`, para presença), com a mesma assinatura do Firebase. As chamadas **esperam o login ser confirmado** antes de chegar ao banco. Use sempre `RPG.db`, nunca `firebase.database()` direto.
  - `RPG.sessao`: Promise que resolve com `{ user, modo }` ou `null`.
  - `RPG.entrar(email, senha)` e `RPG.sair()`.
  - `RPG.cadastrarUsuario({ nome, email, senha, papel })`: cria a conta no Auth numa instância secundária do Firebase (o Mestre continua logado) e grava `/usuarios/{uid}` e o papel numa única atualização. Se o banco recusar, a conta recém-criada é apagada.
  - `RPG.perfil()`: `{ nome, email, modo }` da conta logada, para o cabeçalho. O nome é o da ficha do HUD eRPG atribuída à conta; sem ficha, o de `/usuarios` (ou o e-mail).
  - `RPG.atribuicoes(fichas)` e `RPG.ouvirAtribuicoes(cb)`: `{ uid: { ficha, nome } }` dos jogadores atribuídos às fichas de `metaverso/hud/fichas`. **Toda ferramenta que lista ou mostra jogadores usa isto**: só os atribuídos aparecem, com o nome da ficha no lugar do nome da conta.
  - `RPG.escaparHtml(valor)`.
- O papel vem do banco: `/mestres/{uid} = true` ou `/jogadores/{uid} = true`. Um Mestre pode **criar** essas entradas (pela página de cadastro), mas não alterar nem apagar: trocar ou revogar papel continua sendo pelo Console do Firebase. Qualquer pessoa pode criar a própria conta de Jogador em `cadastro_jogador.html` (`RPG.cadastrarJogador`): as regras deixam a conta gravar só `/jogadores/{seu uid}` e `/usuarios/{seu uid}` com papel `jogador` e o e-mail do token, na mesma atualização. `/usuarios/{uid}` guarda nome, e-mail e papel, e só Mestres leem a lista toda (cada conta lê apenas o próprio registro, para o cabeçalho mostrar o nome).
- `localStorage['rpg_modo_sessao']` é **só um cache para a interface**. As páginas leem esse cache de forma síncrona em `const modoAtual = ...`. O `sessao.js` confere o cache contra o banco e recarrega a página se ele estiver errado.
- Toda página inclui `<script src="js/firebase-config.js"></script>` antes de `js/sessao.js`. As páginas internas usam `<script src="js/sessao.js" data-exigir-login></script>` e, sem sessão válida, voltam para `index.html`.
- Em `localhost`/`127.0.0.1`, o `sessao.js` ignora o `firebase-config.js` e usa uma configuração fixa do projeto demo, apontando para os emuladores.
- O `sessao.js` bloqueia o carregamento em iframe, exceto dentro do `index.html` (mesma origem e com `#iframes-container`). Tudo é gerenciado numa janela só: os cards do hub não são links (`<a class="card" data-arquivo="...">`), não há botão nem atalho para abrir uma ferramenta em outra janela, e o Sair fica no topo do hub. As guias saem dos cards: ferramenta nova só precisa de um card com `data-arquivo`. As páginas continuam podendo ser abertas direto pela URL (necessário, por exemplo, para o overlay do OBS), mas sem cabeçalho.
- **As verificações `if (modoAtual !== 'mestre') return;` no front são apenas UX.** Quem impede um jogador de escrever são as regras em `database.rules.json`. Nunca trate uma checagem no navegador como controle de segurança.

## Regras de segurança (obrigatórias)

1. **Todo dado do banco ou do usuário que entrar em `innerHTML` passa por `RPG.escaparHtml`** (em geral apelidado de `const esc = RPG.escaparHtml;`). Se não houver marcação, prefira `textContent` ou `innerText`.
2. **Nunca interpole dados em handlers inline** (`onclick="f('${id}')"`): escapar HTML não protege ali. Use `data-*` mais `addEventListener`, ou delegação de eventos. O padrão está em `ligarAcoes()` de `sistema_de_confidentes.html`. `onclick` inline só é aceitável com valores fixos, sem interpolação.
3. **Escape `\${` não existe em template string**: ele gera o texto literal `${...}`. Esse bug já quebrou vários botões.
4. URLs vindas do banco (imagens, links) só são aceitas se começarem com `https://`.
5. Valores numéricos do banco usados em loops, tamanhos ou estilos devem ser convertidos e limitados (ex.: `Math.min(100, Math.max(1, parseInt(v, 10) || 1))`), para um dado malicioso não travar o navegador.
6. **Novo nó no banco exige entrada em `database.rules.json`**, porque a raiz nega tudo. Siga o padrão existente: leitura para mestres e jogadores, escrita só para mestres. Se jogadores precisarem escrever, crie uma regra específica e restrita, com `.validate` (exemplo: as compras em `loja`, que conferem estoque, PR e preço com ajuste na mesma atualização).
7. **CSP**: toda página tem o mesmo `<meta http-equiv="Content-Security-Policy">`. Ao adicionar uma origem externa (script, estilo, fonte, API), atualize a CSP **em todas as páginas**. Não adicione `'unsafe-eval'` nem curingas amplos (`*`, `https:` em `script-src`).
8. **Bibliotecas de CDN** devem ter versão fixa e `integrity` (SRI) com `crossorigin="anonymous"`. Para calcular o hash:
   `curl -sL URL | openssl dgst -sha384 -binary | openssl base64 -A`.
   O Tailwind Play CDN é exceção, porque o CDN não envia CORS e o SRI falharia.
9. **Nunca versione a configuração real do Firebase** (apiKey, appId, URLs do projeto) nem qualquer senha ou token. O `js/firebase-config.js` do repositório tem que continuar `null`: o valor real só existe nos secrets do GitHub e é gerado no deploy. Não coloque o ID do projeto real em HTML/JS: a CSP usa `https://*.firebaseapp.com` justamente para isso.
10. Ações destrutivas do Mestre (resetar, excluir) pedem `confirm(...)`.

## Como criar uma página nova

1. Copie o `<head>` da `loja.html` (a página não leva cabeçalho; o hub fornece o topo): CSP, `referrer`, o bloco de favicons (`assets/favicon/`), a fonte Oswald, `assets/css/layout.css`, os três scripts do Firebase com SRI, `js/firebase-config.js` e `js/sessao.js` com `data-exigir-login`. Coloque o conteúdo em `<main class="conteudo">`, usando `.bloco`, `.btn` e os tokens de cor do layout.
2. No script da página, use:
   ```js
   const db = RPG.db;
   const esc = RPG.escaparHtml;
   const modoAtual = localStorage.getItem('rpg_modo_sessao') || 'jogador';
   ```
3. Grave no banco só quando `modoAtual === 'mestre'`. Para os jogadores, escute com `db.ref('<nó>').on('value', ...)`.
4. Adicione o nó em `database.rules.json` e um card no `index.html`.
5. Avise o usuário de que as regras precisam ser **publicadas no Firebase** (console ou `firebase deploy --only database --project <id>`). Editar o arquivo não muda nada no banco.
6. O workflow de deploy copia `*.html`, `js/*.js` e a pasta `assets/` (inclui `assets/css/`). Se a página usar arquivos em outra pasta, inclua no passo "Montar o site".

## Testar localmente (Firebase Local Emulator Suite)

Em `localhost`/`127.0.0.1`, o `js/sessao.js` conecta automaticamente aos emuladores de Auth (porta 9099) e Database (porta 9000), usando o projeto demo `demo-fonte-negra`. **Produção nunca é tocada**: projetos `demo-*` não conseguem falar com serviços reais, e não é preciso `firebase login`. As regras de `database.rules.json` também valem no emulador.

Requisitos: Node 18+ e Java 11+ no PATH.

```bash
node emulador/iniciar.js               # tudo num comando: emuladores + seed; dados em emulador/dados/ (--limpo, --abrir)
```

Equivalente manual (o `iniciar.js` faz isto, e também procura Java em `JAVA_HOME` e no JBR das IDEs JetBrains):

```bash
npx firebase-tools emulators:start     # site em http://127.0.0.1:5000, painel em http://127.0.0.1:4000
node emulador/seed.js                  # em outro terminal: cria as contas e os papéis (pode repetir)
```

| Conta | Senha | Papel |
|---|---|---|
| `mestre@rpg.com` | `mestre123` | Mestre (nome "Mestre de Teste") |
| `jogador@rpg.com` | `jogador123` | Jogador (nome "Jogador de Teste") |

- Essas credenciais **só existem no emulador**. Nunca crie contas com elas no projeto real: as senhas estão públicas no Git.
- Os dados do emulador somem quando ele é encerrado. Para mantê-los, use `--import emulador/dados --export-on-exit` (a pasta está no `.gitignore`).
- Para testar regras sem navegador, use a REST do emulador: `GET/PUT http://127.0.0.1:9000/<nó>.json?ns=demo-fonte-negra-default-rtdb&auth=<idToken>`. O header `Authorization: Bearer owner` ignora as regras, como o console.
- A CSP libera o emulador do banco (`127.0.0.1:9000`) em `script-src`, `connect-src` e `frame-src`. Isso é necessário porque, depois de uma falha de WebSocket, o SDK grava `firebase:previous_websocket_failure` no `localStorage` e passa a usar long-polling (scripts JSONP mais um iframe). Sem essas origens, o login fica preso em `banco-indisponivel`. Não remova essas origens.
- O Realtime Database **não guarda arrays vazios** (`[]` volta como `undefined`). Todo dado lido do banco precisa de valores padrão, como em `normalizarEstado()` de `sistema_de_confidentes.html` e em `isAvailableNow()` de `map_total.html`.
- Abrir o HTML com `file://` não funciona: a CSP usa `'self'` e o Auth exige origem http(s).
- Para testar o caminho de produção sem publicar, sirva o site num host que não seja `localhost` (ex.: `python -m http.server 8766 --bind 127.0.0.2`). Com o placeholder, deve aparecer o aviso "Configuração do Firebase ausente". Para testar com a configuração real, gere o arquivo com `.github/scripts/gerar-firebase-config.js` e **restaure o placeholder antes de qualquer commit**.
- Sem login, toda página interna deve redirecionar para `index.html`. Isso é esperado.
- Para verificar CSP e erros sem interface, use o Chrome headless via DevTools Protocol: com `--remote-debugging-port`, capture `Runtime.consoleAPICalled`, `Runtime.exceptionThrown` e `Log.entryAdded` por alguns segundos reais. `--dump-dom` com `--virtual-time-budget` não espera o WebSocket do Firebase e dá falso negativo. Também escute o evento `securitypolicyviolation`.
- Checagem rápida de sintaxe dos scripts embutidos: extraia cada `<script>` sem `src` e passe por `new Function(codigo)` no Node.
- Não escreva no banco de produção durante testes sem pedir ao usuário. É o mesmo banco usado pela mesa.

## Git e deploy

- O `origin` local é o fork `stsmuniz/fonte_negra_tabletop`. O site publicado sai de `gabrielbgoncalves/fonte_negra_tabletop`, então mudanças chegam lá por PR.
- O deploy é feito pelo GitHub Actions (`.github/workflows/deploy-pages.yml`) a cada push na `main`. O Pages precisa estar com *Source: GitHub Actions*. Passo a passo em `docs/DEPLOY.md`.
- `.idea/` é configuração local da IDE: não faça commit.
- Faça commit ou push só quando o usuário pedir.

## Problemas conhecidos

- Alguns textos têm restos de geração como `[cite: 5]` (grimório, velvet room, confidentes). São conteúdo, não código. Só remova se o usuário pedir.
- A CSP ainda permite `'unsafe-inline'` por causa dos `onclick` estáticos e dos `<style>`/`<script>` embutidos. Ao mexer numa página, prefira `addEventListener`, para um dia ser possível remover isso.
- O Tailwind Play CDN não é recomendado para produção (ele mesmo avisa no console). Migrar para um CSS compilado exigiria um build. Combine com o usuário antes.
