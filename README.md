# Simulações Interativas de Física — Eletromagnetismo

Conjunto de simulações web interativas desenvolvidas para visualização, experimentação e estudo prático de conceitos de **Eletrostática** e **Eletromagnetismo** diretamente no navegador, utilizando renderização gráfica em `<canvas>` e cálculos vetoriais em tempo real.

---

## Módulos e Simulações

| Arquivo | Simulação | Conceitos Abordados |
| :--- | :--- | :--- |
| `index.html` | **Menu Principal** | Hub central de navegação entre todas as simulações do projeto. |
| `lei-de-coulomb.html` | **Lei de Coulomb** | Interação eletrostática entre cargas pontuais, módulo da força elétrica, atração e repulsão. |
| `desafio-das-placas.html` | **Desafio das Placas** | Campo elétrico uniforme entre placas paralelas eletrizadas e deflexão de cargas. |
| `regra-da-mao.html` | **Regra da Mão Direita** | Orientação vetorial em 3D ($\vec{F}$, $\vec{v}$ e $\vec{B}$) para força magnética em cargas em movimento. |
| `simulador-lancador-particulas.html` | **Lançador de Partículas** | Dinâmica e trajetória de partículas carregadas submetidas a campos elétricos e magnéticos. |
| `sandbox.html` | **Modo Sandbox** | Ambiente livre de experimentação para configurar cargas, campos e observar vetores resultantes. |

---

## Estrutura de Arquivos

```text
fisica/
├── docs/                                # Documentação complementar e materiais de apoio
├── index.html                           # Página inicial do projeto
├── global.css                           # Folha de estilos compartilhada entre as telas
├── lei-de-coulomb.html                  # Simulador da Lei de Coulomb
├── desafio-das-placas.html              # Simulador de placas paralelas
├── regra-da-mao.html                    # Visualizador interativo da Regra da Mão Direita
├── simulador-lancador-particulas.html   # Simulador de lançamento e trajetória de partículas
├── sandbox.html                         # Ambiente livre de testes físicos
└── README.md                            # Documentação do repositório

Tecnologias Utilizadas
HTML5 (<canvas>) — Estrutura das interfaces e renderização gráfica das partículas, trajetórias e vetores.

CSS3 (global.css) — Estilização responsiva e padronização visual dos controles.

JavaScript (ES6+) — Motor físico, atualização de quadros (requestAnimationFrame), álgebra vetorial e interatividade com o mouse.
