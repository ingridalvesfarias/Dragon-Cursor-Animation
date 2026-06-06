# Dragon Cursor Effect

Um efeito visual interativo e animado onde uma criatura serpentina "dragão" persegue o cursor do mouse na tela. Este projeto utiliza a potência do SVG para renderização vetorial e JavaScript para cálculos de física procedural.

## 🚀 Como funciona

A animação utiliza uma técnica de **encadeamento de segmentos**. Cada parte do corpo segue o segmento anterior, criando um efeito de arrasto fluido (estilo "spring physics"). 

* **Cabeça:** Movida diretamente pela posição do ponteiro do mouse com uma leve suavização (easing).
* **Corpo:** Composto por múltiplas instâncias de elementos SVG (`Cabeza`, `Aletas`, `Espina`) que ajustam sua posição e rotação baseados no segmento que está à frente.

## 🛠 Tecnologias Utilizadas

* **HTML5:** Estrutura do documento e definição do `viewBox` do SVG.
* **CSS3:** Estilização base para garantir o preenchimento total da tela.
* **JavaScript (ES6+):** Lógica principal de física, manipulação dinâmica de DOM e `requestAnimationFrame` para performance.
* **SVG:** Vetores definidos via paths e gradientes lineares.

## Imagem do Projeto:
<img src="img/imagem do projeto.png" alt="imagem do projeto">

## 📂 Estrutura do Projeto

```text
/
├── index.html       # Estrutura do SVG e importação dos scripts
├── style.css        # Reset básico e configuração do container
├── script.js        # Lógica de animação e movimentação do dragão
└── README.md        # Documentação do projeto
