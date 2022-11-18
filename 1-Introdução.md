## Caminho mais curto de viagem para Assistir à Copa do Mundo do Qatar.

<div align="justify">

<p align="center">
  <img src="images/Modern_Doha.jpg" height = "650"></img>
</p>

Figura 01 Doha / Qatar [[1]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias)

Nem só de rotas diretas vive o homem… E se eu quiser viajar do aeroporto de Confins (CFN) até Doha (DOH), será que existe uma rota direta conectando os dois aeroportos? Vamos achar a rota mais curta para essa viagem.

### Procurando opções para chegar no meu destino

>  Aeroportos Nacionais conetados a Confins.

|                                     |                                     |
| ----------------------------------- | ----------------------------------- |
| 1. CFN#Confins-MG-BRL               | 21. IPT#Ipatinga-MG-BRL             |
| 2. BRR#Barreiras-BA-BRL             | 22. JER#Jericoacoara-CE-BRL         |
| 3. BEL#Belém-PA-BRL                 | 23. JPE#João Pessoa-PB-BRL          |
| 4. BRS#Brasília-DF-BRL              | 24. JUN#Jundiaí-SP-BRL              |
| 5. CAB#Cabo Frio-RJ-BRL             | 25. MCO#Maceió-AL-BRL               |
| 6. CAM#Campinas-SP-BRL              | 26. MAR#Marabá-PA-BRL               |
| 7. CAR#Carajás-PA-BRL               | 27. MOC#Montes Claros-MG-BRL        |
| 8. COM#Comandatuba-BA-BRL           | 28. NAT#Natal-RN-BRL                |
| 9. CON#Congonhas-SP-BRL             | 29. POA#Porto Alegre-RS-BRL         |
| 10. CUI#Cuiabá-MT-BRL               | 30. POS#Porto Seguro-BA-BRL         |
| 11. CUR#Curitiba-PR-BRL             | 31. REC#Recife-PE-BRL               |
| 12. FOR#Fortaleza-CE-BRL            | 32. RIP#Ribeirão preto-SP-BRL       |
| 13. FOZ#Foz do Iguaçu-PR-BRL        | 33. SAL#Salvador-BA-BRL             |
| 14. FLO#Florianópolis-SC-BRL        | 34. SAD#Santos Dumont-RJ-BRL        |
| 15. GOI#Goiânia-GO-BRL              | 35. SAO#São Luís-MA-BRL             |
| 16. GOV#Governador Valadares-MG-BRL | 36. UBE#Uberaba-MG-BRL              |
| 17. GUA#Guanambi-BA-BRL             | 37. BER#Uberlândia-MG-BRL           |
| 18. GRU#Guarulhos-SP-BRL            | 38. VIT#Vitoria-ES-BRL              |
| 19. ILH#Ilhéus-BA-BRL               | 39. VCO#Vitória da Conquista-BA-BRL |
| 20. IMP#Imperatriz-MA-BRL           |

> Aeroportos Internacionais conectados a Confins

|                                |     |
| ------------------------------ | --- |
| 40. CPA#Cidade do Panamá-PA-PA |
| 41. LPT#Lisboa-AZ-PT           |

Bem, mas e se eu pesquisasse nesses quarenta aeroportos que eu consigo chegar partindo de CFN, informações obtidas em [[2]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias)

Com a lista de aeroportos, consigo fazer uma busca por cada um desses aeroportos pra tentar descobrir se algum deles tem uma rota direta pra DOH.

Seleciono o primeiro aeroporto dessa minha lista de pesquisa e vou atrás de descobrir todas as rotas que partem dele, pra saber se alguma delas vai para DOH…

Pesquisando, consigo ver que não existe uma rota partindo de Confins (CFN) que me leve até Doha (DOH). Eu marco que já verifiquei CFN, pra não correr o risco de verificá-lo novamente mais tarde e adiciono todas as rotas partindo de CFN pra que eu verifique mais tarde.

Beleza, agora posso verificar o próximo aeroporto da minha lista, nesse caso Barreiras (BRR). Faço o mesmo processo que fiz anteriormente, primeiro verifico se alguma rota partindo dele me leva até o meu destino, até encontrar o aeroporto que tenha rota para Doha (DOH).

Verificação concluída. Então sei que tem uma rota que me leva de Confins (CFN) pra  São Paulo (GRU) e de lá tem um vôo que me leva pra Doha (DOH), que por sinal é o único vôo partindo do Brasil para Doha, informações obtidas em [[3]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias), logo minha programação ficará mais simples.

Sabendo que o caminho, que encontrei, tem o menor número de conexões possível, podem ter outros caminhos com o mesmo número de conexões, mas o algoritmo de pesquisa em largura pára ao encontrar o primeiro deles.
Com essas informações em mãos, parte-se para a pesquisa em Literatura, para depois implementar os códigos.

### Embasamento teórico

Segundo Cormen, dado um grafo G = (V, E) e um vértice fonte s, a busca em largura explora sistematicamente as arestas de G para “descobrir” cada vértice que pode ser alcançado a partir de s. O algoritmo calcula a distância (menor número de arestas) de s até cada vértice que pode ser alcançado. Produz também uma “árvore de busca em largura” com raiz s que contém todos os vértices que podem ser alcançados. Para qualquer vértice v que pode ser alcançado de s, o caminho simples na árvore de busca em largura de s até v corresponde a um “caminho mínimo” de s a v em G, isto é, um caminho que contém o menor número de arestas. O algoritmo funciona em grafos dirigidos, bem como em grafos não dirigidos.

A busca em largura tem esse nome porque expande a fronteira entre vértices descobertos e não descobertos uniformemente ao longo da extensão da fronteira. Isto é, o algoritmo descobre todos os vértices à distância k de s, antes de descobrir quaisquer vértices à distância k + 1.

Para controlar o progresso, a busca em largura pinta cada vértice de branco, cinza ou preto. No início, todos os vértices são brancos, e mais tarde eles podem se tornar cinzas e depois pretos.

Após a inicialização, a busca em largura nunca pinta um vértice de branco e, assegura-se que cada vértice seja colocado na fila no máximo uma vez, e portanto, é retirado da fila no máximo uma vez. As operações de enfileirar e desenfileirar demoram o tempo O(1) e, assim, o tempo total dedicado a operações de fila é O(V). Como o procedimento varre a lista de adjacências de cada vértice somente quando o vértice é desenfileirado, varre cada linha de adjacências no máximo uma vez. Visto que a soma dos comprimentos de todas as listas de adjacências é Q(E), o tempo total gasto na varredura das listas de adjacências é O(E). A sobrecarga de inicialização é O(V) e, portanto, o tempo de execução total do procedimento BFS é O(V + E). Assim, a busca em largura é executada em tempo linear em relação ao tamanho da representação por lista de adjacências de G.

### Exemplo da Literatura

Segundo Martin GrandJean [[4]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias), a pesquisa em largura (em inglês, breadth-first search ou BFS) é um dos algoritmos mais simples para realizar uma busca num grafo e serve como base para muitos outros algoritmos de grafos. Por meio dele conseguimos responder a duas perguntas:

1. Existe algum caminho que me leve do ponto A ao ponto B?
2. Qual o caminho mínimo entre o ponto A e o ponto B?

<p align="center">
  <img src="images/airports-map.png" height = "450"></img>
</p>

### Funcionamento do algoritmo

Antes de mostrar qualquer linha de código é importante entendermos como o algoritmo funciona. Para isso, vamos tomar como base a imagem acima. Nela estão mapeados todos os aeroportos do mundo (vértices) assim como os vôos, ou rotas, que existem entre eles (arestas). A título de curiosidade, são 3.275 aeroportos e 37.153 rotas diretas, dados de 2016.

<p align="center">
  <img src="images/Airports-network.gif" height = "530"></img>
</p>

 Este “mapa” é o resultado da aplicação de um algoritmo de layout direcionado à força [[6]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias) em um gráfico de 3.275 aeroportos (37.153 rotas únicas – o total ponderado é maior porque muitas companhias aéreas fazem a mesma rota), baseado em [[OpenFlights]](https://github.com/MiliWerneck/grafo-aeroporto/wiki/3-Refer%C3%AAncias) dados.


Com esse algoritmo é possível descobrir se existe alguma rota no grafo, entre o aeroporto de origem e de destino, percorrendo o menor caminho, ou seja, o caminho com menos passos intermediários (nesse caso, rota com menos conexões).

### Modelagem matemática

O modelo matemático para o problema de caminho mais curto do nó 1 ao nó n de um grafo G = (N,E), N = {1, 2, ..., n}.

> Variáveis:

xij pertence {0,1} -> ativação, ou não do arco (i, j)

> Parâmetros:

cij ->  custo unitário do fluxo em (i, j)

S(j) -> é o conjunto dos nós sucessores de j

P(j) ->  é o conjunto dos nós predecessores de j

> Função Objetivo:

![Scrennshot](images/eq%2001.png)

> Restrições:

![Scrennshot](images/eq%2002.png)

Para resolução do problema de caminho mínimo, existem algoritmos alternativos mais simples e mais eficientes do que o método simplex.

## Algoritmo de Dijkstra e Floyd Warshall para caminhos mínimos

> O algoritmo de Dijkstra é um algoritmo guloso, que busca uma solução para o problema do caminho mínimo de origem única. Funciona em grafos orientados e não orientados, no entanto, todas as arestas devem ter custos não negativos.

> Floyd Warshall Algorithm é um exemplo de programação dinâmica, de algoritmo de caminho mais curto com todos os pares, o que significa que calcula o caminho mais curto entre todos os pares de nós.

Complexidades de tempo:

- Complexidade de tempo do algoritmo de Dijkstra: O (E + log V)

- Complexidade de tempo de Floyd Warshall: O (V3 )

Outros pontos:

- Podemos usar o algoritmo de caminho mais curto de Dijskstra para encontrar todos os caminhos mais curtos de pares, executando-o para cada vértice. Mas a complexidade de tempo disso seria O (VE + Log V), que pode ir (V 3 Log V) no pior caso.

- Outro fator importante de diferenciação entre os algoritmos é o seu trabalho em sistemas distribuídos. Ao contrário do algoritmo de Dijkstra, Floyd Warshall pode ser implementado em um sistema distribuído, tornando-o adequado para estruturas de dados como Graph of Graphs (usado em mapas).

- Por último, Floyd Warshall funciona para arestas negativas, mas nenhum ciclo negativo , enquanto o algoritmo de Dijkstra não funciona para arestas negativas.

<div>