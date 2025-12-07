# Atualizando Relatório Financeiro com Foco na Experiência do Usuário

## Objetivo do desafio

Modificar o relatório criativo — o primeiro que criamos juntos — com foco na experiência do usuário. Acompanhe o vídeo para entender as alterações realizadas neste processo (adicione o link do vídeo na seção "Como assistir").

Leve em consideração os seguintes pontos de design ao construir seu relatório:

- **Posicionamento**: Organize elementos para guiar o olhar do usuário pelas informações mais importantes.
- **Contraste**: Use contraste para hierarquizar informações e garantir legibilidade.
- **Proporção áurea**: Considere proporções equilibradas entre painéis e espaços em branco para um layout harmonioso.
- **Segmentação dos dados**: Separe visualmente segmentos e grupos de dados para facilitar a leitura e a comparação.
- Inserir os botões de navegabilidade.
- Modificar a segunda página de forma similar ao que foi demonstrado para a primeira página.
- Modificar os botões de navegabilidade para destacar foco e seleção (hover, active, seleção de filtro).
- Criar menus de navegabilidade em cada página.
- O estilo dos botões é livre — sinta-se à vontade para experimentar cores, formas e animações sutis.
- O relatório é composto por 3 páginas.

## Sugestões de implementação (Power BI)

- Crie botões usando a ferramenta de botão do Power BI e configure ações de navegação entre páginas.
- Use camadas e alinhamento (snap to grid/align) para manter consistência no posicionamento.
- Para destacar foco/seleção: utilize variações de cor, bordas e sombras leves; considere também usar bookmarks + seleção para estados mais complexos.
- Separe visualmente áreas com retângulos transparentes ou cartões para reforçar a segmentação.

## Instruções detalhadas (botões de navegação — Power BI)

- Criar botões básicos:

  1. Inserir > Botão > (Blank / Shape / Image).
  2. Em Formatar > Ação: ativar `Ação` e selecionar `Navegação de página` ou `Bookmark`.
  3. Definir destino (nome da página) e `Tooltip` para acessibilidade (ex.: "Ir para Visão Geral").
  4. Ajustar tamanho e alinhamento (use `Format Painter` para replicar estilos).
- Estados e seleção (usar bookmarks para simular modos):

  1. Crie a aparência padrão do botão (cor de fundo, borda, ícone).
  2. No painel `Selection`, agrupe elementos que compõem o botão (ícone + forma + rótulo).
  3. Use bookmarks para criar estados: `Default`, `Hover` (ou `Focus`), `Active/Selected`.
  4. Configure ações nos botões para ativar bookmarks quando necessário (ex.: para mostrar um menu aberto).

## Estilos para destacar foco e seleção

- Regras práticas:
  - **Default:** fundo transparente ou neutro, ícone e texto em cor secundária.
  - **Hover / Focus:** leve alteração de tom (+5–10% luminosidade) e sombra sutil.
  - **Selected / Active:** cor de acento sólida, borda ou underline; ícone em branco se aplicável.
  - Use transições visuais simples (sem animações pesadas) para manter desempenho.
  - Defina `Tab order` no Power BI para que usuários que navegam por teclado cheguem facilmente aos botões.

## Menus de navegação por página

- Barra de navegação superior (sugestão):
  - Coloque um `menu` com 3 botões fixos (uma por página) no topo ou lateral.
  - Crie um estado visual que indique a página atual (ex.: cor principal no botão ativo).
  - Para menus mais complexos, use bookmarks combinados com painéis de seleção para mostrar/ocultar submenus.
