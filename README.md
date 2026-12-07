# 📋 Formulário Multi-Step Acessível

Interface de cadastro e checkout em múltiplas etapas desenvolvida com **HTML5 Semântico** e **CSS3 puro**, com foco em acessibilidade web (WAI-ARIA), navegação por teclado e layout responsivo sem dependência de JavaScript ou frameworks externos.

🔗 **Acesse o projeto online:** [formul-rio-multi-step-acess-vel.onrender.com](https://formul-rio-multi-step-acess-vel.onrender.com)

---

## 🎯 Funcionalidades e Destaques Técnicos

- **Acessibilidade e Semântica Web:**
  - Agrupamento lógico de campos com `<fieldset>` e `<legend>` para melhor leitura por tecnologias assistivas.
  - Associação explícita entre `<label for="...">` e `<input id="...">` em todos os campos.
  - Navegação de etapas estruturada com `<nav>`, lista ordenada `<ol>` e atributos ARIA (`aria-label`, `aria-current="step"`, `aria-labelledby`, `aria-hidden="true"`, `role="status"`, `aria-live="polite"`).
- **Fluxo Completo de Checkout:** Integração entre a página inicial do formulário (`index.html`) e a página de conclusão (`confirmacao.html`), mantendo o estado visual do indicador de progresso.
- **Indicador de Progresso (*Stepper*):** Barra de etapas construída com Flexbox e pseudoelemento `::before` para conectar os passos visualmente.
- **Estados de Foco Visíveis:** Destaque claro em `:focus` nos campos de texto e seleção, além de `:focus-visible` nos botões de envio e retorno para facilitar a navegação via teclado (`Tab`).
- **Layout Responsivo:** Grade adaptável com **CSS Grid** (`repeat(auto-fit, minmax(290px, 1fr))`) combinada com **Flexbox** para alinhamento interno dos cartões e do resumo financeiro.
- **Design System com Variáveis CSS:** Cores centralizadas no `:root` para consistência visual e manutenção simplificada.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (Tags semânticas e atributos WAI-ARIA)
- **CSS3** (CSS Grid, Flexbox, Custom Properties, Pseudoelementos, Estados de Foco)

---

## 📂 Estrutura de Arquivos

```text
├── index.html         # Estrutura semântica e acessível do formulário
├── confirmacao.html   # Página de confirmação após a finalização da compra
├── style.css          # Estilização do stepper, cards, estados de foco e responsividade
└── README.md          # Documentação do projeto