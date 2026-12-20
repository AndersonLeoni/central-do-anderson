# Central do Anderson

SaaS pessoal que centraliza as minhas aplicações, a rotina diária, a grade de
estudos e o mapa de hábitos — tudo num lugar só.

É um app web autônomo em **um único `index.html`** (HTML, CSS e JavaScript,
sem dependências e sem build). Os dados ficam salvos no navegador, via
`localStorage` — nada é enviado para servidor.

## Módulos

- **🏠 Hoje** — resumo do dia: progresso da rotina, aulas de hoje, hábitos de
  hoje (com sequências) e os próximos blocos da rotina.
- **🧩 Aplicações** — grade das minhas 10 aplicações (Painel da Periodização,
  Controle de Gastos e Investimentos, Editor Dither e Pixel Art, Criador de
  Proxy e Polaroid, Hub de Materiais de IA, App de Estudos de Xadrez, Social
  Media, Book-to-Skills, Arsenal de Skills de IA e Rotina 8h20), com busca,
  filtro por categoria e favoritos. Apps com endereço público têm botão
  **Abrir**; os internos são abertos pela central.
- **🗓️ Rotina diária** — blocos com horário, editável (adicionar/remover),
  marcar como feito e barra de progresso do dia.
- **🎓 Grade de estudos** — a "escola" da semana, somando **8h20/semana**,
  com sexta leve:
  - Espanhol — 2h20
  - curso.dev/ia (Felipe Deschamps) — 2h30
  - Fundamentos de Python (DIO) — 2h40
  - Liderança — 0h50

  Cada aula pode ser marcada como feita e cada matéria tem o campo
  **"onde parei"**, para retomar de onde parou.
- **🔥 Mapa de hábitos** — heatmap das últimas 12 semanas, sequência atual
  (streak) de cada hábito, marcar o dia e adicionar/remover hábitos.

Também dá para **exportar e importar backup** dos dados em `.json`, no rodapé
da página — útil para trocar de aparelho ou de navegador.

## Como abrir

Basta abrir o `index.html` no navegador (duplo clique no arquivo funciona).

## Como publicar

### GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e salve.
4. Em alguns minutos o app fica no ar em
   `https://AndersonLeoni.github.io/central-do-anderson/`.

### Vercel

1. Importe este repositório em [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other** (não precisa de build nem de pasta de saída).
3. Clique em **Deploy**.

## Dados e privacidade

- Tudo (rotina, marcações, hábitos, favoritos, "onde parei") fica no
  `localStorage` do navegador onde o app foi aberto.
- Não há conta, login, rastreamento nem envio de dados.
- Limpar os dados do navegador apaga o histórico — use o backup em `.json`
  de tempos em tempos.
- Como os dados são por navegador, o celular e o computador têm registros
  separados, a menos que você exporte de um e importe no outro.
