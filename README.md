# 🚀 Mundo SENAI 2026 — Front-end Além do Visual

> **"Front-end é muito além de deixar o site bonito."**

Apresentação web interativa desenvolvida em **arquivo único (single-file HTML)** para o **Mundo SENAI 2026**, demonstrando na prática os pilares do desenvolvimento Front-end moderno: **UI/UX, Responsividade, Acessibilidade, Performance e Interatividade** — tudo sem frameworks e 100% funcional offline.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Offline First](https://img.shields.io/badge/Offline--First-5b2bd9?style=for-the-badge)

---

## ✨ Destaques Interativos

A apresentação conta com **14 slides** (~17 minutos de duração sugerida) que transformam conceitos teóricos em demonstrações ao vivo:

- **🌌 Fundo Animado em Canvas 2D:** Partículas binárias (`0` e `1`) em perspectiva com efeito de profundidade, rastro de movimento e aberração cromática na abertura e no encerramento.
- **🍕 Comparador Antes e Depois:** Slider interativo (`clip-path` + `input[type=range]`) contrastando um layout confuso com um redesign focado em hierarquia, contraste e conversão (*Pizzaria do Zé*).
- **🎨 Demo de CSS ao Vivo:** Editor de código embutido com aplicação instantânea no preview e 3 presets rápidos para demonstrar o impacto do CSS na legibilidade e no visual.
- **📱 Simulador Responsivo Real:** Exibe o mesmo site simultaneamente em **Computador (1280px)**, **Tablet (768px)** e **Celular (390px)** usando **CSS Container Queries (`@container`)** e `ResizeObserver` para escala proporcional.
- **🎯 Desafios com a Plateia:**
  - *Desafio 1 (A ou B):* Comparação prática de hierarquia visual e contraste.
  - *Desafio 2 (Ache os 3 erros):* Mockup clicável para identificar problemas reais de acessibilidade e legibilidade.
- **🏆 Quiz Final & Confetes:** 8 perguntas interativas para engajamento do público, finalizando com animação de confetes no encerramento.

---

## ⌨️ Atalhos de Teclado e Navegação

Pensada para apresentações ao vivo e navegação acessível sem mouse:

| Atalho / Gesto | Ação |
| :--- | :--- |
| `→`, `PageDown`, `Espaço` ou *Swipe ←* | Próximo slide |
| `←`, `PageUp` ou *Swipe →* | Slide anterior |
| `M` | Abre/fecha o menu de índice dos slides |
| `F` | Ativa/desativa o modo tela cheia |
| `Esc` | Fecha o menu |
| `1`, `2`, `3` | Controla presets na *Demo CSS*, posições no *Antes/Depois* e destaque de telas na *Responsividade* |
| `R` ou `Enter` | Revela respostas nos desafios e no quiz |
| `N` | Próxima pergunta no *Quiz final* |

---

## 🛠️ Arquitetura e Decisões Técnicas

- **Zero dependências externas (100% Offline):** Fontes customizadas (`Libron` em WOFF) e logotipo embutidos via **Base64**, além de ícones vetoriais **SVG inline** (`<symbol>` / `<use>`). Basta abrir o arquivo `.html` em qualquer navegador.
- **CSS Moderno:** Uso de Custom Properties (`:root`), `clamp()` para tipografia fluida, **Container Queries (`@container`)**, `clip-path`, Flexbox, CSS Grid e cards em estilo neumórfico.
- **Acessibilidade nativa:** Suporte completo a teclado, `:focus-visible`, atributos ARIA (`aria-label`, `aria-live="polite"`) e detecção de `prefers-reduced-motion: reduce` para desativar animações e o loop do Canvas quando solicitado pelo sistema.
- **Controle de Apresentação:** Cronômetro em tempo real, barra de progresso superior, tempo estimado por slide e sincronização de rota via URL hash (`#abertura`, `#demo`, `#responsivo`, etc.).

---

## ▶️ Como executar

1. Faça o download ou clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/mundo-senai-2026-frontend.git](https://github.com/seu-usuario/mundo-senai-2026-frontend.git)
