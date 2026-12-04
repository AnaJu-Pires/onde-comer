# Onde Comer? — Protótipo navegável

App para decisões alimentares em grupo: restrições, orçamento e vontades individuais, votação secreta e roleta de desempate.

Projeto da disciplina **GRUIHCO — Interação Humano-Computador** (IFSP Guarulhos, 2º semestre de 2026, Prof. Thiago).

**Equipe (ECO):** Ana Júlia, Gabriel de Souza, Maria Eduarda e Raul Melo.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `index.html` | Página de entrega: problema, personas, jornada, alternativas, heurísticas, requisitos, fluxo, design system, plano de avaliação e o protótipo embutido |
| `prototipo/index.html` | Protótipo navegável (app mobile). Cada tela pode ser aberta direto por `#tela` (ex.: `prototipo/#vote`) |

Página estática em HTML, CSS e JavaScript puros, sem build e sem dependências (só as fontes Baloo 2 e Nunito do Google Fonts). Publicada no GitHub Pages a partir da branch `main`.

Para rodar localmente: `python3 -m http.server` na raiz e abrir `http://localhost:8000`.
