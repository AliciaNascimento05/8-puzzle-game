# 8-puzzle-game

O jogo 8-puzzle é um clássico desafio de lógica e raciocínio. Ele consiste em um tabuleiro 3x3, contendo oito peças numeradas de 1 a 8 e um espaço vazio (representado pelo número 0). O objetivo é organizar as peças em uma sequência específica (normalmente de 1 a 8, com o espaço vazio ao final) movendo as peças para o espaço vazio, sempre deslizando uma de cada vez.

## O projeto se trata da implementação de cinco agentes guiados a objetivo criados para resolver o problema do 8-puzzle
* O **BFS (Breadth-First Search)** explora todos os nós em um nível antes de avançar para o próximo nível. Isso significa que ele começa pelo nó inicial, analisa seus vizinhos, depois os vizinhos dos vizinhos, e assim por diante, até encontrar o nó objetivo. Ele Garante que a solução encontrada é a de menor custo (no contexto de número de passos), desde que todos os movimentos tenham o mesmo custo. Estrutura de Dados Utilizada: Fila para gerenciar os nós que ainda precisam ser explorados. Espaço: Como mantém todos os nós visitados e a fila, BFS pode consumir muita memória em problemas com grandes espaços de estados.
  
* O **DFS (Depth-First Search)**, ou Busca em Profundidade, é um algoritmo clássico utilizado para explorar grafos e resolver problemas em que é necessário percorrer caminhos ou estados, como o 8-puzzle. Ele segue uma abordagem baseada em profundidade, indo o mais longe possível ao longo de um caminho antes de voltar e explorar alternativas. Diferentemente do BFS, o DFS não garante encontrar o caminho mais curto até a solução, já que ele pode seguir caminhos longos ou "inúteis" antes de chegar ao objetivo. Estrutura de Dados Utilizada: Ele usa uma estrutura de pilha (pode ser uma pilha explícita ou recursão). Espaço: O DFS geralmente usa menos memória do que a Busca em Largura (BFS), pois precisa armazenar apenas o caminho atual e seus vizinhos imediatos. Limite de Profundidade: Sem um limite de profundidade, o DFS pode ficar preso em caminhos infinitos (em problemas sem uma solução direta ou com ciclos). Para evitar isso, muitas vezes se usa o DFS com limite de profundidade ou variantes como o Aprofundamento Iterativo (IDDFS).

* O **IDFS (Iterative Deepening Depth-First Search)**, ou Aprofundamento Iterativo, é um algoritmo de busca que combina os pontos fortes do DFS (Busca em Profundidade) e do BFS (Busca em Largura). É uma abordagem prática para problemas de busca em árvores e grafos onde o espaço de estados é muito grande, como o 8-puzzle. Repetição de estados: Nas iterações iniciais, o algoritmo pode explorar os mesmos estados várias vezes, o que pode torná-lo mais lento do que o DFS ou BFS em certos casos. Tempo: Embora a repetição seja controlada pelo incremento de profundidade, o tempo gasto em estados já visitados é uma desvantagem comparada ao BFS em algumas situações.

* O **A*** é um algoritmo de busca informada muito utilizado para encontrar o caminho ótimo em problemas de navegação, jogos, robótica e otimização. Ele combina dois elementos fundamentais:
  1. g(n): o custo real para chegar até o estado atual.
  2. h(n): uma estimativa do custo para alcançar o estado objetivo.

  A avaliação dos estados é feita pela função f(n) = g(n) + h(n), garantindo um equilíbrio entre explorar caminhos mais promissores e minimizar o custo total.

* A **Busca Gulosa (Greedy Best-First Search)** é um algoritmo de busca informada que utiliza exclusivamente uma heurística para guiar a expansão dos nós. Diferente do A*, que equilibra o custo já acumulado (g(n)) e uma estimativa do custo futuro (h(n)*), a busca gulosa considera apenas a estimativa, tornando a função de avaliação:

  𝑓 ( 𝑛 )
  
  ℎ ( 𝑛 )

  Isso significa que a busca gulosa sempre escolhe expandir o nó que parece mais próximo da solução, sem levar em conta o custo já percorrido.
