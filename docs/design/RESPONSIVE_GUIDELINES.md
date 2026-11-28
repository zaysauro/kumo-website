# Diretrizes de Responsividade — Ecossistema Kumo

Vale para o site institucional e para os produtos (CRM, Meu Caixa, MeuPedido, MeuSebo).
Princípio: **o celular não é o desktop encolhido.** Cada tela define o que é essencial em cada tamanho.

## 1. Larguras de referência

| Faixa | Largura | Uso típico | Validar em |
|---|---|---|---|
| Celular | 320–639px | Consulta e ações rápidas | 320, 375, 414 |
| Tablet | 640–1023px | Balcão, caixa, salão | 768, 834 |
| Desktop | 1024–1439px | Trabalho diário | 1024, 1280 |
| Desktop largo | ≥ 1440px | Gestão e análises | 1440, 1920 |

Breakpoints (mobile-first): `640px`, `1024px`, `1440px`. Adicione outros só quando o conteúdo pedir, nunca por aparelho.

## 2. Regras gerais

- **Zero rolagem horizontal** da página entre 320 e 1920px. Só tabelas, gráficos e blocos de código podem rolar, cada um dentro do próprio contêiner (`overflow-x: auto`).
- **Área de toque mínima de 44×44px** em celular e tablet. Links em texto corrido ganham `padding` vertical.
- **Margem lateral:** `clamp(16px, 4vw, 32px)` nos produtos; `clamp(16px, 5vw, 48px)` no site.
- **Texto:** corpo com no mínimo 16px no celular. `font-size` abaixo de 16px em `input` faz o iOS dar zoom, então não use.
- **Layouts:** usar grid e flex com `gap`, filhos com `min-width: 0` e textos longos com `overflow-wrap: anywhere`.
- **Imagens e prévias:** `max-width: 100%`, sempre com `width`/`height` ou `aspect-ratio` para não gerar CLS.
- **Header e sidebar fixos** compensam âncoras com `scroll-margin-top`.

## 3. Navegação nos produtos

| Tamanho | Padrão |
|---|---|
| Desktop | Sidebar fixa (240–256px) com grupos, recolhível para 64–72px com ícones e tooltips |
| Tablet | Sidebar recolhida por padrão; abre por cima do conteúdo |
| Celular | Barra inferior com as **4 ou 5 ações mais usadas** + "Mais", que abre a lista completa agrupada. Topo com o título da tela e uma ação principal |

A ação principal de cada produto fica sempre ao alcance do polegar no celular: "Novo lead" (CRM), "Nova venda" (Meu Caixa), "Novo pedido" (MeuPedido), "Registrar venda" (MeuSebo).

## 4. Tabelas

- **Desktop:** tabela completa, cabeçalho fixo, números alinhados à direita (`tabular-nums`), ações no fim da linha.
- **Tablet:** esconder colunas secundárias (marcadas no código como "secundárias") e mostrá-las no detalhe.
- **Celular:** cada linha vira um **cartão** com 2 ou 3 informações principais e as ações num menu "⋯". Filtros vão para uma folha inferior (bottom sheet).
- Nunca encolher a tabela até ficar ilegível.

## 5. Formulários

- **Uma coluna no celular.** No tablet e no desktop, duas colunas só para campos curtos e relacionados (cidade/UF, data/hora).
- Rótulo sempre visível acima do campo; erro abaixo, em texto, associado com `aria-describedby`.
- **Botões de ação:** no celular, fixos ao pé da tela (barra com `env(safe-area-inset-bottom)`); no desktop, alinhados ao fim do formulário.
- Teclado certo para cada campo: `inputmode="decimal"` em valores, `tel` em telefone, `email`, `numeric` em CPF/CNPJ.

## 6. Modais e diálogos

- **Desktop e tablet:** diálogo centralizado, com largura máxima de 560px (formulários) ou 760px (detalhes).
- **Celular:** folha inferior em tela cheia ou quase cheia, com cabeçalho fixo, rolagem interna e ações fixas embaixo.
- Altura máxima de `100dvh`; nunca cortar o botão de confirmar.

## 7. Dashboards

- **Celular:** um indicador por linha ou em pares, na ordem de importância; gráficos em largura total, com no máximo 6 a 8 pontos visíveis e rolagem horizontal própria.
- **Tablet:** 2 colunas. **Desktop:** 3 ou 4 colunas, com o gráfico principal ocupando 2.

## 8. Telas operacionais (PDV, comandas, cozinha)

- **Tablet em paisagem é o alvo principal** do MeuPedido e do PDV do Meu Caixa.
- Botões de produto com no mínimo 64px de altura e busca sempre visível.
- Ações destrutivas longe das ações frequentes, sempre com confirmação.

## 9. Checklist por tela

- [ ] 320, 375, 768, 1024, 1280 e 1440px sem rolagem horizontal
- [ ] Nada sobreposto nem cortado; textos longos quebram
- [ ] Áreas de toque ≥ 44px no celular e no tablet
- [ ] Navegação utilizável com uma mão no celular
- [ ] Tabelas legíveis (cartões no celular)
- [ ] Modais cabem na tela, com a ação final visível
- [ ] Teclado não cobre o campo em foco
- [ ] Tema escuro (onde houver) validado nos três tamanhos
