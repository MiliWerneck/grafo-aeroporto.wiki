## CLASSE: ATRIBUTOS

### FUNÇÕES:

<div align="justify">

>### Read:
- LER ENTRADA: Faz a leitura do arquivo de entrada, tokeniza inicialmente pela (#) pegando o da esquerda como sigla, e o restante da direita tokeniza 3 vezes pelo (-), sendo aeroporto - estado - país.

- LER INSERÇÃO: Faz a leitura do arquivo de inserção, e tokeniza 2 siglas pelo (-), sendo origem e destino dos aeroportos.

>### Vertice: sigla, aeroporto, estado, pais, lista de vértices acessíveis.

>### Grafo: quantidade de vértices, quantidade de arestas, lista de adjacência dos vértices.
- Inicia os vértices do grafo pela quantidade de vértices lida do arquivo de entrada e inicialmente a quantidade de arestas é zero.
- Após ler o arquivo de inserção é feita uma pesquisa primeiro nos vértices presentes no grafo, depois insere a origem no destino e o destino na origem, e para cada inserção é incrementado a quantidade de vértices.

>### BFS:
- Tendo um ponto de origem e destino, é verificado todas as opções de adjacência daquele ponto sem retornar nele, e pra cada ponto de adjacência encontrado é repetido o processamento até encontrar o destino informado.
- Ao encontrar o destino é feito a impressão contrária do pai do destino continuamente até que o pai seja a origem, sendo encontrada a origem, serão impressos ospais encontrados, que representam o caminho a se percorrer.


<div>