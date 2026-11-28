# Auditoria de Design — Ecossistema Kumo

Data: 28/11/2026. Base: código da `main` de cada repositório (`zaysauro/*`), produção acessada no navegador em desktop (1280px) e celular (375px).
Escopo: Kumo institucional, Kumo CRM, Meu Caixa, MeuPedido, MeuSebo. **Fora do escopo:** Amparo e Cadena, que são projetos independentes da Kumo.

> Limitação: as áreas logadas (CRM, Meu Caixa, MeuPedido, MeuSebo) foram auditadas pelo código. A validação visual delas exige contas de teste ou ambiente de homologação (ver §7).

---

## 1. Resumo executivo

| | Rotas | Estado visual | Principal problema | Prioridade |
|---|---|---|---|---|
| **Site institucional** | 16 páginas + 11 jogos | Três identidades diferentes no mesmo domínio | A home no ar (creme + serifa + terracota) contradiz o azul institucional; produção servida de branch fora da `main` | **P0** |
| **Kumo CRM** | 31 páginas · 13 APIs | Funcional, visualmente denso e "empilhado" | 16 CSS sobrepostos, 330 cores fixas, 209 `!important`; sidebar com 19 itens sem grupos | **P1** |
| **Meu Caixa** | 27 páginas · 6 APIs | Boa base (verde), pouco sistema | 204 cores fixas e só 10 tokens; preço divergente (79,90 × 79,99) | **P1** |
| **MeuPedido** | 25 páginas · 31 APIs | Identidade forte (floresta/carvão) só no marketing e no login | 100 estilos inline; páginas internas sem componentes compartilhados | **P1** |
| **MeuSebo** | 4 páginas (protótipo) | Landing editorial bonita, gestão crua | Sem domínio Kumo; sem `/esqueci-senha` na `main`; branches de auth em andamento | **P2** |

**Diagnóstico central:** não existe uma fundação comum. Cada produto escreve cores, raios, sombras e espaçamentos à mão, então qualquer redesign página a página voltaria a divergir. A Fase 2 precisa criar **tokens e componentes base em cada app** antes de redesenhar as telas.

---

## 2. Achados críticos (resolver antes de qualquer redesign)

1. **Produção do site fora da `main`.** O domínio serve a branch `redesign/home-papel` (`acef7a8`, 14/11). A `main` está em `dcb8ebf`. Qualquer merge na `main` derrubaria a home atual e as páginas de download do PokéDeck, do Curitiba em Foco e do WA Archive. **Ação:** consolidar `main` = conteúdo publicado.
2. **A identidade da home contradiz a direção de marca.** A home no ar usa papel creme `#F4F1EA`, Fraunces e terracota, justamente o visual que a própria biblioteca de design marca como "padrão de IA". A direção oficial agora é **azul institucional** (`#1E3A5F`, `#2B5C8A`, `#0F2440`, `#EEF3F8`, `#3D4A5C`).
3. **Preço inconsistente no Meu Caixa.** A landing diz "A partir de R$ 79,90" no hero e "R$ 79,99" no `<title>`; o cadastro diz R$ 79,99; a tela de Assinatura usa 79,90 como padrão. Precisa de decisão comercial; o redesign não altera preços.
4. **O MeuSebo não está no domínio Kumo** (`meusebo.vercel.app`) e aparece como "Em breve" no site.

---

## 3. Inventário de rotas

Legenda: 🌐 pública · 🔐 autenticação · 🏠 dashboard · 📋 operacional · ⚙️ configuração/admin · 📄 legal. Prioridade: P1 (fluxo diário ou primeira impressão), P2 (uso frequente), P3 (ocasional).

### 3.1 Site institucional — `sistemakumo.com.br` (`kumo-website`, HTML estático)

| Rota | Tipo | Estado atual | Problemas | Prioridade |
|---|---|---|---|---|
| `/` | 🌐 | Creme + Fraunces + terracota (`home-papel`) | Fora do azul institucional; cards de produto viraram lista simples, sem prévia da interface real | P1 |
| `/sites` | 🌐 | Azul-marinho com degradê, botões lilás, DM Sans/Manrope | Terceira identidade; o lilás não pertence à marca; 9.200px no celular | P1 |
| `/projetos` | 🌐 | Branco + verde, Manrope | Quarta paleta; usa `styles.css` antigo e o menu antigo | P2 |
| `/jogos` + 11 jogos | 🌐 | Arcade próprio | Fora da marca por natureza; só alinhar header, rodapé e voltar | P3 |
| `/termos`, `/privacidade` | 📄 | Estilo antigo, texto corrido | Sem hierarquia de leitura nem índice | P2 |
| Downloads (`/curitiba-em-foco`, `/wa-archive`, PokéDeck) | 🌐 | Só na branch publicada | Herdam estilos diversos | P3 |
| Modal "Área do cliente" | 🔐 | Funcional | Visual da versão anterior | P2 |

### 3.2 Kumo CRM — `crm.sistemakumo.com.br` (`crm-imobiliario`, Next 15 + Supabase)

| Rota | Tipo | Observação | Prioridade |
|---|---|---|---|
| `/` | 🌐 | Landing de 70KB (hero, planos, FAQ, 12 modais) | P1 |
| `/login`, `/esqueci-senha`, `/redefinir-senha`, `/convite`, `/acesso` | 🔐 | Card centralizado genérico; botão azul `#3B6FD8` diferente da marca | P1 |
| `/assinar`, `/assinatura/status`, `/cobranca` | 🔐 | `/assinar` já tem o recibo (Etapa 4c) | P2 |
| `/leads` | 🏠📋 | Carteira de leads | P1 |
| `/kanban` | 📋 | Funil; 6 modais; personalização local | P1 |
| `/atendimentos`, `/followups`, `/visitas`, `/calendario`, `/journal` | 📋 | Formulários + listas | P2 |
| `/propostas`, `/contratos`, `/documentacao` | 📋 | Tabelas com estilos inline | P2 |
| `/imoveis` (19KB), `/simulador` | 📋 | CSS Modules próprios: visual destoante | P2 |
| `/inteligencia`, `/relatorios`, `/dashboard-gerencial` | 🏠 | Indicadores e tabelas | P1 |
| `/prospeccao`, `/importacao`, `/integracoes/meta` | ⚙️ | 11 estilos inline em `/prospeccao` | P3 |
| `/gestao`, `/auditoria`, `/configuracoes`, `/plataforma/empresas` | ⚙️ | Tabelas densas e muitos modais | P2 |

**Navegação:** sidebar com **19 itens em lista plana** (Leads → Configurações) + `BottomNav` no celular. Faltam grupos (Comercial, Agenda, Documentos, Análises, Administração) e estados ativos consistentes.
**CSS:** `globals` + `dark-mode` + `responsive` + `theme` + `theme-tokens` + `sidebar-theme` + `mobile-theme` + `visual-refresh` + 5 CSS Modules: 135KB, 330 cores, 209 `!important`, 321 regras de tema escuro. É arqueologia de camadas: cada redesign anterior adicionou um arquivo por cima, sem remover nada.
**Estados:** 10 `alert()`/`confirm()` nativos; "Carregando…" em texto puro (12×); só 5 skeletons.

### 3.3 Meu Caixa — `meucaixa.sistemakumo.com.br` (`MeuCaixa`, Next 15 + Supabase + Recharts)

| Rota | Tipo | Observação | Prioridade |
|---|---|---|---|
| `/` | 🌐 | Landing verde com mock de dashboard; preço divergente | P1 |
| `/login`, `/cadastro`, `/esqueci-senha`, `/redefinir-senha`, `/convite`, `/onboarding`, `/acesso-indisponivel` | 🔐 | Card centralizado; logo Kumo grande | P1 |
| `/dashboard` | 🏠 | Indicadores do dia | P1 |
| `/dashboard/vendas` (PDV, 18 modais), `/vendas/historico` | 📋 | PDV já com Receipt Printer | P1 |
| `/dashboard/caixa`, `/dashboard/financeiro` (41KB, 7 formulários, 6 tabelas) | 📋 | Financeiro é a tela mais complexa do ecossistema | P1 |
| `/dashboard/produtos` (+ `/importar`), `/estoque`, `/clientes`, `/fornecedores`, `/filiais` | 📋 | Cadastros com tabelas | P2 |
| `/dashboard/relatorios` | 🏠 | Recharts | P2 |
| `/dashboard/configuracoes` (+ `/usuarios`, `/comprovante`, `/upgrade`) | ⚙️ | Assinatura já com recibo | P2 |
| `/dashboard/ajuda` | ⚙️ | Texto | P3 |
| `/termos`, `/privacidade` | 📄 | Mínimas | P3 |

**Navegação:** `DashboardNav` + `MobileDashboardNav`. **CSS:** `globals.css` com 1.088 linhas, 204 cores, só 10 variáveis. **Estados:** 10 `alert()`/`confirm()`, nenhum skeleton.

### 3.4 MeuPedido — `meupedido.sistemakumo.com.br` (`MeuPedido`, Next 15 + Neon + Better Auth)

| Rota | Tipo | Observação | Prioridade |
|---|---|---|---|
| `/` | 🌐 | Landing escura floresta/carvão, forte | P2 |
| `/login`, `/cadastro`, `/recuperar-senha`, `/redefinir-senha`, `/onboarding` | 🔐 | Login bem resolvido na identidade | P2 |
| `/painel` | 🏠 | Visão geral | P1 |
| `/pdv`, `/comandas`, `/mesas`, `/cozinha` (+ `/imprimir`), `/entregas`, `/operacao` | 📋 | Operação em tempo real; 9 a 15 estilos inline por página | P1 |
| `/cardapio`, `/cardapio/gerenciar`, `/fichas-tecnicas`, `/estoque`, `/clientes` | 📋 | Cadastros | P2 |
| `/caixa`, `/comprovante`, `/relatorios` | 📋 | `/comprovante` com recibo | P2 |
| `/configuracoes`, `/assinatura`, `/suporte` | ⚙️ | `/suporte` quase vazia | P3 |

**Navegação:** sidebar com 15 itens em 4 grupos, recolhível; botão "＋ Novo pedido" no topo. É a melhor estrutura de navegação do ecossistema. **CSS:** 31KB, mas **100 estilos inline**: o visual das telas internas está espalhado nos componentes. **Atenção:** a branch `codex/multidevice-homologacao-20261022` (81 arquivos) mexe em `pdv`, `layout` e componentes; qualquer redesign deve ser coordenado com ela.

### 3.5 MeuSebo — `meusebo.vercel.app` (`MeuSebo`, Next 15 + Tailwind 4 + Drizzle/Neon + Better Auth)

| Rota | Tipo | Observação | Prioridade |
|---|---|---|---|
| `/` | 🌐 | Landing editorial (creme, serifa, verde-garrafa), bonita e coerente com livros | P2 |
| `/entrar`, `/cadastrar` (+ `/esqueci-senha`, `/redefinir-senha` em branch) | 🔐 | Simples | P2 |
| `/gestao` | 🏠📋 | Estoque e vendas num painel só | P1 |

Protótipo: o README lista pendências (papéis, caixa, financeiro, assinatura). Branches `feat/auth-hardening`, `feat/auth-tenancy` e `codex/commercial-foundation` estão ativas.

---

## 4. Inconsistências entre módulos

| Tema | Situação |
|---|---|
| **Marca Kumo** | O logo aparece em tamanhos e tratamentos diferentes (gigante no login do Meu Caixa, pequeno no CRM, ausente no MeuPedido). Não existe um selo "Um produto Kumo" padronizado. |
| **Tipografia** | Site: Fraunces + Inter. `/sites`: Manrope + DM Sans. CRM: DM Sans + Manrope via `next/font`. Meu Caixa: Arial/system. MeuSebo: serifa editorial. |
| **Login** | Cinco logins diferentes: card branco com botão azul (CRM), card branco com botão verde (Meu Caixa), escuro (MeuPedido) e simples (MeuSebo). Nenhum tem o mesmo padrão de erro, "mostrar senha" e links. |
| **Botões** | Raios de 6 a 999px, alturas de 34 a 52px e de 3 a 5 variantes por app. |
| **Tabelas** | Sem padrão de cabeçalho fixo, alinhamento numérico, densidade, paginação ou estado vazio. |
| **Feedback** | `alert()`/`confirm()` nativos (20× no CRM e no Meu Caixa); mensagens de sucesso e erro com estilos diferentes em cada tela. |
| **Carregamento** | "Carregando…" em texto puro na maioria das telas; só 5 skeletons no ecossistema. |
| **Movimento** | `prefers-reduced-motion` raro (2 a 4 ocorrências por app); transições ad hoc. |
| **Tema escuro** | Só o CRM tem tema escuro (321 regras). Meu Caixa e MeuSebo não têm. |

---

## 5. Componentes a (re)construir em cada app

Base comum (mesma API, visual por produto): `Button` · `Input`/`Select`/`Textarea` com label e erro · `Field` · `Card`/`Panel` · `Table` (cabeçalho, números à direita, vazio, carregando) · `Badge`/`Status` · `Modal`/`Dialog` com foco preso · `ConfirmDialog` (substitui `confirm()`) · `Toast` (substitui `alert()`) · `Skeleton` · `EmptyState` · `PageHeader` · `Tabs` · `Sidebar` com grupos e `MobileNav` · `AuthLayout` (login, cadastro, senha) · `ProductBadge` "Um produto Kumo".

Regra: **os componentes envolvem as classes e os handlers que já existem**, sem trocar lógica, chamadas de API nem estados.

---

## 6. Proposta de melhoria (direção)

- **Institucional:** azul Kumo como base (`#0F2440` profundo, `#1E3A5F` principal, `#2B5C8A` secundário, `#EEF3F8` fundo, `#3D4A5C` texto). Tipografia sem serifa e precisa (Linear/Vercel), um único acento de ação e cards de produto clicáveis com prévia animada da interface real.
- **Produtos:** a mesma fundação (escala, espaçamento, raios, componentes, estados) com **cor e tom próprios**:
  - **CRM:** azul-cobalto, denso e organizado.
  - **Meu Caixa:** verde financeiro, numérico e tabular.
  - **MeuPedido:** floresta e carvão, operacional e de alto contraste.
  - **MeuSebo:** editorial, papel e verde-garrafa.
- **UX:** sidebars agrupadas; tabelas com hierarquia; formulários em grupos lógicos; feedback por toast e diálogo; skeletons; estados vazios com ação; mobile com navegação inferior própria.

---

## 7. Bloqueios e dependências

1. **Contas de teste ou homologação** para CRM, Meu Caixa e MeuPedido: sem login não há como validar visualmente as ~80 telas internas no navegador. Hoje os previews do CRM e do Meu Caixa não têm variáveis de ambiente.
2. **Acesso à Vercel expirado** neste conector: é preciso reautorizar o time para acompanhar previews e deploys.
3. **Branches paralelas:** MeuPedido (homologação multidevice) e MeuSebo (auth) mexem nas mesmas telas.
4. **Decisões comerciais:** o preço do Meu Caixa (79,90 × 79,99).
