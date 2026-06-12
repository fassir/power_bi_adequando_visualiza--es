<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F9BD4,50:2E75B6,100:16265F&height=200&section=header&text=Power%20BI%20Visualizações&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Adequação%20e%20Boas%20Práticas%20de%20Visualização%20de%20Dados&descAlignY=58&descSize=18" width="100%"/>

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Microsoft](https://img.shields.io/badge/Microsoft-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://microsoft.com/)
[![Data Viz](https://img.shields.io/badge/Data%20Visualization-Best%20Practices-orange?style=for-the-badge)](https://powerbi.microsoft.com/)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Microsoft](https://img.shields.io/badge/Microsoft-0078D4?style=flat-square&logo=microsoft&logoColor=white)](https://microsoft.com/)
[![Accessibility](https://img.shields.io/badge/Acessibilidade-WCAG-blue?style=flat-square)](https://www.w3.org/WAI/WCAG21/quickref/)

</div>

---

## 🎯 Sobre o Projeto

Projeto de **adequação de visualizações no Power BI**, com foco em boas práticas de design de dados, acessibilidade e escolha correta do tipo de gráfico para cada contexto analítico. O repositório reúne dashboards `.pbix` revisados e documentação estruturada com checklists de verificação por página.

O objetivo principal é demonstrar como transformar relatórios funcionais em relatórios **realmente eficazes** — eliminando ruído visual, garantindo acessibilidade e escolhendo o gráfico certo para cada dado.

---

## 🗂️ Estrutura do Repositório

```
power_bi_adequando_visualizações/
├── *.pbix                          # Dashboards Power BI
├── assets/
│   └── README.md                   # Guia de assets visuais
└── notes/
    └── page_checklists.md          # Checklist de verificação por página
```

---

## 💡 Tecnologias

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=windows&theme=dark)](https://powerbi.microsoft.com/)

</div>

| Tecnologia | Uso |
|------------|-----|
| Power BI Desktop | Criação e edição dos dashboards |
| Power BI Service | Publicação e compartilhamento |
| Power Query (M) | Transformação de dados |
| DAX | Medidas e colunas calculadas |

---

## ✅ Checklist de Adequação de Visualizações

<details>
<summary><strong>📊 Escolha do Tipo de Gráfico</strong></summary>

| Objetivo da Visualização | Gráfico Recomendado | Evitar |
|--------------------------|--------------------|----|
| Comparar categorias | Barras horizontais / Colunas | Pizza com muitas fatias |
| Mostrar tendência temporal | Linha / Área | Barras agrupadas |
| Parte de um todo (≤ 5 itens) | Pizza / Rosca | Gráfico de barras empilhado 100% |
| Distribuição | Histograma / Box plot | Gráfico de linha |
| Correlação entre variáveis | Dispersão (Scatter) | Tabela simples |
| KPI único | Cartão / Medidor | Gráfico de barras |
| Dados geográficos | Mapa preenchido / Bolhas | Tabela de países |

</details>

<details>
<summary><strong>♿ Boas Práticas de Acessibilidade</strong></summary>

```
✅ Contraste mínimo 4.5:1 entre texto e fundo
✅ Não depender apenas de cor para transmitir informação
✅ Rótulos de dados visíveis (não só na legenda)
✅ Texto alternativo em todos os visuais
✅ Navegação por teclado habilitada
✅ Títulos descritivos em todos os gráficos
✅ Fontes ≥ 12pt em labels de dados
✅ Tooltip informativo e acessível
```

</details>

<details>
<summary><strong>🎨 Design e Hierarquia Visual</strong></summary>

```
Hierarquia recomendada por página:
┌─────────────────────────────────────┐
│  TÍTULO DA PÁGINA (destaque máximo) │
├──────────────┬──────────────────────┤
│  KPIs        │  Gráfico Principal   │
│  (resumo)    │  (área maior)        │
├──────────────┴──────────────────────┤
│  Gráficos de suporte (menor ênfase) │
├─────────────────────────────────────┤
│  Segmentadores / Filtros            │
└─────────────────────────────────────┘
```

- Paleta de cores consistente em todo o relatório
- Máximo 5-7 cores distintas por relatório
- Espaçamento uniforme entre visuais (padding mínimo 8px)
- Grid alinhado para todos os elementos

</details>

---

## 📋 Checklist por Página

<details>
<summary><strong>🗒️ Template de Checklist (notes/page_checklists.md)</strong></summary>

```markdown
## Página: [Nome da Página]

### Visuais presentes
- [ ] Título descritivo e objetivo
- [ ] Tipo de gráfico adequado ao dado
- [ ] Rótulos visíveis ou tooltip informativo
- [ ] Cores acessíveis (contraste verificado)
- [ ] Sem excesso de elementos (máx. 6-8 visuais/página)

### Filtros e Interatividade
- [ ] Segmentadores posicionados de forma intuitiva
- [ ] Cross-filtering configurado adequadamente
- [ ] Bookmarks documentados (se aplicável)

### Dados
- [ ] Fonte de dados documentada
- [ ] Última atualização visível
- [ ] Sem valores nulos não tratados

### Revisão Final
- [ ] Revisado no Power BI Service (mobile + desktop)
- [ ] Exportado como PDF para validação
```

</details>

---

## 🔍 Antes × Depois

<details>
<summary><strong>📈 Exemplos de adequações realizadas</strong></summary>

```
ANTES                           DEPOIS
─────────────────────────────────────────────────────
Pizza com 12 fatias          → Barras horizontais ordenadas
Gráfico de linha sem eixo    → Linha com eixo Y iniciando em 0
Cores aleatórias              → Paleta temática consistente
Título genérico "Vendas"     → "Vendas por Região — 2024"
Sem rótulos de dados          → Rótulos nas barras principais
Tabela com 20 colunas         → Tabela focada + drillthrough
```

</details>

---

## 🚀 Como Usar

1. **Clone** o repositório ou baixe os arquivos `.pbix`
2. **Abra** o Power BI Desktop
3. **Carregue** o arquivo `.pbix` desejado
4. **Consulte** `notes/page_checklists.md` para entender as adequações feitas
5. **Adapte** os princípios para seus próprios projetos

```
Requisito: Power BI Desktop (versão mais recente recomendada)
Download: https://powerbi.microsoft.com/pt-br/desktop/
```

---

## 📚 Referências de Boas Práticas

| Fonte | Tema |
|-------|------|
| [Storytelling with Data](https://www.storytellingwithdata.com/) | Princípios de visualização |
| [Microsoft Power BI Docs](https://learn.microsoft.com/pt-br/power-bi/) | Documentação oficial |
| [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/) | Diretrizes de acessibilidade |
| [Data Visualization Society](https://www.datavisualizationsociety.org/) | Comunidade e referências |

---

## 👤 Autor

<div align="center">

**Fabio Piassi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fabio-piassi)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fassir)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16265F,50:2E75B6,100:1F9BD4&height=120&section=footer" width="100%"/>
