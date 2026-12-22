1. O que é o projeto

App web (React + TypeScript + Tailwind, mobile-first, dark/hextech) de guia rápido de matchups de League of Legends. Nasceu como "LoL TopLane Tactics" (só Top Lane) e virou LoL Matchup Encyclopedia, cobrindo todas as lanes e todos os campeões.

Uso pretendido: durante a seleção de campeões ou a tela de carregamento, o jogador escolhe Meu campeão vs Inimigo e lê um resumo tático escaneável. Também há o Counter Finder: escolhe-se o inimigo e o app diz quem o counteria.

Idioma da interface e do conteúdo: português do Brasil.
O usuário roda no VS Code, no Windows (pasta C:\Users\reind\OneDrive\Coding\lol-matchup-encyclopedia\toplane-taactics, com o typo "taactics" mesmo). Comandos de terminal são PowerShell.
Projeto Vite (npm create vite@latest, template react-ts), Tailwind CSS v4 via @tailwindcss/vite, ícones lucide-react.
Perfil do usuário (pool padrão)
Riven é o OTP do usuário. Depois vêm Garen e Mordekaiser, para ampliar a pool.
Pool principal do Top (ordem de exibição): Riven, Garen, Mordekaiser, Teemo, Fiora, Renekton.
Secundários: Malphite, Tryndamere. (Nasus saiu da pool padrão.)
Jinx e Kog'Maw são só ADC — não jogam Top. Ficam na pool global, mas só aparecem na lane ADC.
"Secundária" não significa "jogo relativamente bem sem dominar". No prompt original a lista se chamava "Champions Secundários/Pool Aberta"; a IA anterior interpretou isso mal. Na dúvida sobre o que o usuário quer dizer com um termo, perguntar.
A pool é editável no app. A ordem padrão fica em MAIN + POOL (matchupsData.ts), exposta como DEFAULT_POOL e POOL_RANK. O LocalStorage de quem já usou o app guarda a pool antiga: o usuário precisa tocar em Padrão no editor de pool para aplicar a nova.
2. Como rodar
bash
npm install
npm install lucide-react
npm install -D tailwindcss @tailwindcss/vite   # atenção: com "@" no segundo pacote
npm run dev                                     # --host para testar no celular
vite.config.ts: plugins react() e tailwindcss() (de @tailwindcss/vite).
src/index.css: apenas @import "tailwindcss";.
Os arquivos abaixo ficam todos em src/.
Trocar o <title> do index.html para "LoL Matchup Encyclopedia" (o app não mexe nisso).
3. Arquivos entregues (todos em src/)
Arquivo	Papel
App.tsx	UI inteira: header, abas, seletor, guia, editores, Counter Finder, modal de publicação.
matchupsData.ts	Tipos, lista de campeões, lanes, estimativas, índice de matchups, helpers.
matchups.json	Guias completos (fonte única). 225 matchups.
champions.json	Todos os campeões: { id, name } (id do Data Dragon, nome pt-BR). 173 itens.
difficulty.json	Estimativa de dificuldade por lane (sem guia escrito).

Tipagem checada com tsc usando as flags estritas do template do Vite (noUnusedLocals, noUnusedParameters, verbatimModuleSyntax, erasableSyntaxOnly). O app não foi aberto num navegador pela IA; o usuário rodou e aprovou as versões anteriores.

4. Modelos de dados
4.1 matchups.json — array de Matchup
ts
interface Matchup {
  champion: string;            // id do MEU campeão (Data Dragon)
  enemy: string;               // id do inimigo
  status: "favoravel" | "skill" | "desfavoravel";
  goldenRule: string;          // 1-2 frases, conselho principal
  laning: { early: string; mid: string; late: string }; // níveis 1-2, 3-5, 6+
  setup: { runes: string[]; items: string[] };
  summary: string;             // 1 frase final
  draft?: boolean;             // true = gerado em lote, ainda não revisado
}
draft: true está em 218 matchups (todas as geradas em lote). As 7 escritas pelo usuário não têm o campo (= revisadas). A marca some quando o usuário toca em Marcar como revisado ou edita o guia e desmarca Rascunho; ao publicar o JSON, o guia sai sem o campo.
Chave única do par: matchupKey(champion, enemy) = "champion|enemy".
Guias não guardam lane; são tratados como independentes de lane.
Cobertura: Fiora 44, Garen 44, Renekton 44, Teemo 44, Mordekaiser 42 (inimigos: ~46 tops) + as 7 matchups escritas à mão pelo usuário no pedido original (que prevalecem sobre as geradas): Renekton×Volibear, Fiora×Volibear, Teemo×Vladimir, Mordekaiser×Rumble, Mordekaiser×Jayce, Garen×Jax, Mordekaiser×Shen. Total 225.
Ordenado por champion, depois enemy.
4.2 champions.json

[{ "id": "MonkeyKing", "name": "Wukong" }, ...]. Ids são os do Data Dragon (ex.: Chogath, KSante, KogMaw, DrMundo, Belveth, JarvanIV, Leblanc, MonkeyKing). Nomes em pt-BR para A–Wukong (ex.: "Bardo"); de Mordekaiser em diante vieram em inglês (ex.: "Nunu & Willump", "Renata Glasc").

4.3 difficulty.json
json
{ "top": { "champions": ["Aatrox", ...], "fav": { "Aatrox": ["Cassiopeia", ...] } }, "jungle": {...}, "mid": {...}, "adc": {...}, "support": {...} }
fav[A] contém B ⇒ A é favorecido contra B; por espelho B é desfavorável contra A. Qualquer outro par da mesma lane = skill.
Tamanhos: Top 65, Jungle 62, Mid 63, ADC 31, Support 49. Todos os 173 campeões aparecem em ao menos uma lane.
Top atualizado em 25/10/2026 com dados reais da Lolalytics (counters de Top, Emerald+, win rate por confronto). Método: para cada par, o win rate de cada lado é normalizado pela média da própria tabela do campeão (senão campeões fortes parecem favorecidos contra todos); quando os dois lados existem, só vira favorável/desfavorável se concordarem e a margem for ≥ 2 pts; com um lado só, exige ≥ 250 partidas e ≥ 3 pts. Onde o dado é inconclusivo ou inexistente, mantém-se a estimativa antiga. Resultado: 571 relações favorável/desfavorável (eram 229); 1.223 dos 2.080 pares do Top foram decididos por dado.
Limitações desse dado: o patch varia por campeão (só 10 de 53 tabelas são do 16.21; o resto vai de 16.16 a 16.20); 12 campeões do Top não têm tabela própria (Akshan, Heimerdinger, Locke, Neeko, Rengar, Swain, Sylas, Tahm Kench, Twisted Fate, Yorick, Zaahen, Zac) e Poppy, Maokai, Olaf, Aurora e Udyr têm tabela rala demais (ficam só com o dado vindo das tabelas dos outros); win rate de matchup é ruidoso (só 55% dos pares fecham entre os dois lados dentro de ±2 pts mesmo normalizado). Backup do arquivo anterior: data/difficulty.backup-before-top-update.json (só no workspace da IA).
24 guias de Top (todos rascunhos) têm status oposto ao dado; nenhum das 7 escritas pelo usuário. Lista em conflitos-top.md. Os guias continuam prevalecendo sobre a estimativa no app.
Jinx e Kog'Maw foram removidos do Top (ficam só em ADC). Os demais da pool do usuário (Riven, Garen, Mordekaiser, Teemo, Fiora, Renekton, Malphite, Tryndamere) estão no Top.
5. Comportamento do app

Abas

Matchup: botões Meu campeão / Inimigo, botão de inverter, recentes (5 últimos). Mostra o guia em cards: badge de status → Regra de Ouro → Resumo de Rota (🟢 1-2, 🟡 3-5, 🔴 6+) → Setup (runas e itens) → Resumo em 1 frase. Sem guia: se existe estimativa, mostra badge de status + selo "Estimativa · Lane" + botão Criar análise; senão, só "ainda não há análise".
Counter Finder: seletor de lane (Top/Jungle/Mid/ADC/Suporte), escolha do inimigo, checkbox Só campeões da minha pool (ligado por padrão). Lista os campeões da lane agrupados em Counters / Jogáveis / Evite. Linha com guia mostra o summary; linha sem guia traz o selo Estimativa. Tocar abre a aba Matchup com aquele campeão selecionado. Se o inimigo não está na lane marcada, o app avisa e oferece as lanes dele; ao escolher o inimigo, a lane troca sozinha para a primeira em que ele aparece.

Edição e publicação

Lápis ao lado do badge = editor de matchup (status, regra de ouro, 3 fases, runas, itens, resumo). Salva no LocalStorage, com selo "Editada" e botão Restaurar.
Ícone de download no header = modal de publicação: baixa um matchups.json completo (base + edições). O usuário substitui src/matchups.json à mão (o navegador não grava no disco do projeto).
Ao carregar, edições idênticas ao matchups.json são descartadas automaticamente do LocalStorage (sameMatchup, comparação campo a campo).
Engrenagem = editor de pool (grade com os 173 campeões, botão Padrão).

Rascunhos: guia com draft mostra o selo laranja "Rascunho" (aba Matchup e linhas do Counter Finder) e um banner com o botão Marcar como revisado (grava uma cópia sem draft no LocalStorage). No editor há o checkbox Rascunho, que vem marcado se o guia já era rascunho; desmarcar e salvar = revisado.

Precedência do status exibido: edição do usuário (LocalStorage) > matchups.json > estimativa (difficulty.json).

LocalStorage

Chave lol-toplane-tactics:v2 (mantida de propósito para não perder edições antigas): { mine, enemy, recents, pool, custom, lane }. custom é um mapa matchupKey → Matchup.

Ícones

URL: https://ddragon.leagueoflegends.com/cdn/<versão>/img/champion/<id>.png.
A versão embutida é 16.21.1; ao abrir, o app consulta https://ddragon.leagueoflegends.com/api/versions.json e atualiza (cobre campeões novos). Se um ícone falha, aparece a inicial do campeão.
6. Qualidade dos dados (importante)
Guias gerados em lote (218 de 225): escritos por agentes de memória, sem validação contra o jogo. Os próprios agentes avisaram: textos repetitivos entre matchups ("gire o E", "use o W para absorver"), builds/runas repetidas, alguns nomes de habilidade, runa e item em pt-BR possivelmente fora do padrão do cliente (ex.: Presságio de Randuin, Dança da Morte, Eclipse, Lembrete Mortal, Osso Revestido), e vários status discutíveis. Tratar como rascunho. Só as 7 matchups do usuário são fonte confiável.
Estimativas de dificuldade (difficulty.json): Top vem de dados da Lolalytics (ver 4.3). As outras lanes (Jungle, Mid, ADC, Support) ainda são as estimativas antigas, que vieram de arquivos já presentes no workspace de uma rodada anterior que não aparece na conversa. Foi validada a estrutura (ids válidos, sem conflitos, espelho consistente), não o conteúdo. São conservadoras: a maioria dos pares fica como "skill". Na Jungle, 32 dos 62 campeões não têm nenhuma relação marcada.
Guias existem só para Garen, Mordekaiser, Teemo, Fiora e Renekton no Top + o que o usuário escrever. Riven (o OTP) ainda não tem nenhum guia, nem Malphite, Tryndamere ou as outras lanes: só estimativa.
7. Histórico das decisões
Prompt original: PWA mobile-first, estrutura de card rígida (badge, Regra de Ouro, Resumo de Rota, Setup, Resumo em 1 frase), mock das 7 matchups.
Pedidos seguintes: editar champion pool; ter todos os matchups no banco → escolhido o recorte 5 mains × todos os tops (~200) com editor no app para correção.
Renomeado para LoL Matchup Encyclopedia; criado o Counter Finder; criada a publicação de edições no JSON (as 7 matchups manuais foram movidas do .ts para o JSON para que o JSON seja a única fonte).
Expansão para todas as lanes e todos os campeões: escolhido só dificuldade (favorável/skill/desfavorável) para todas as lanes, marcada como "Estimativa" no app.
(23/10) Marcação de rascunho nos guias gerados; pool reordenada com Riven em primeiro; Jinx e Kog'Maw removidos do Top.
8. Pendências e ideias
[ ] PWA de verdade: não há manifest.webmanifest nem service worker (sugestão: vite-plugin-pwa).
[ ] Refinar estimativas, começando pela Jungle (muitas lacunas) e pelo Top (muitos "skill"). Gerar uma lane por vez para não estourar o limite de sessão.
[x] Marcar guias gerados como "rascunho" (feito em 23/10/2026).
[ ] Guias do Riven contra os tops (AGUARDANDO CONFIRMAÇÃO EXPLÍCITA DO USUÁRIO — não iniciar sem ele pedir; "sem preferência" não conta como OK): ~45 matchups, já com draft: true. Depois, se ele quiser, Malphite e Tryndamere. Fazer um campeão por vez por causa do limite de sessão. Garen e Mordekaiser já têm guias (44 e 42).
[ ] Guias para Jinx e Kog'Maw só fariam sentido contra ADCs (lane ADC), não contra tops.
[ ] Reescrever os guias mais genéricos com texto específico por kit, e conferir nomes de runas/itens no cliente pt-BR.
[ ] Guias para a pool secundária (Nasus, Riven, Malphite, Tryndamere, Jinx, Kog'Maw) e para outras lanes.
[ ] Padronizar nomes pt-BR dos campeões de Mordekaiser em diante (hoje vêm em inglês).
[ ] Guias não têm lane; se o mesmo par existir em lanes diferentes, hoje só cabe um guia.
[ ] Opcional: importar matchups.json pelo app; busca por habilidade/tag; filtro por status no Counter Finder.
