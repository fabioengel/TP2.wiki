# TP2
Este conteúdo refere-se ao Trabalho Prático 2 da disciplina de Gestão de Redes do Programa de Pós-Graduação em Informática da UFPR.

A seguir, instruções para reprodução e respostas para os três exercícios propostos.

## Instruções de uso
O repositório está divido em 3 partes, uma para cada exercício proposto. Dentro do diretório "datagrump" de cada exercício encontram-se os shell scripts exe1.sh, exe2.sh e exe3.sh. Escolha em cada um deles os valores a serem utilizados. Para o exe1 é possível definir tamanho de janela. Para o exe2 é possível definir o tamanho da janela inicial e os valores de alfa e beta (explicados mais adiante). Após executar o script, o resultado será salvo no(s) diretório(s) result_exe*.

Para criação dos gráficos e tabelas, basta executar os scripts em python exe1.py, exe2.py e exe3.py.

## Exercı́cio de aquecimento A:

Ao aumentar o tamanho da janela, obtém-se maior throughput, entretanto, aumenta-se também o atraso. Testes iniciais mostraram que um tamanho pequeno da janela, entre 10 e 15, maximiza a potência (relação taxa de transferência/atraso). Os testes iniciais mostraram também pouquíssima variação sobre o atraso obtido, algo em torno de 4 ms entre as execuções. Por este motivo, optou-se por executar 5 vezes a simulação para cada tamanho de janela selecionado e tomar sua média. Foram adotados os seguintes tamanhos: 
* '1' '2' '3' '4' '5' '6' '7' '8' '9' '10' '11' '12' '13' '14' '15' '16' '17' '18' '19' '20' '22' '24' '26' '28' '30' '40' '50' '60' '70' '80' '90' '100' '110' '120' '130' '140' '150' '160' '170' '180' '190' '200' '220' '240' '280' '300' '350'.

O gráfico a seguir exibe a relação entre throughput/atraso no qual cada ponto representa o valor médio obtido por meio das 5 execuções para cada tamanho de janela.

![](https://github.com/fabioengel/TP2/blob/master/fig1.png)
Observe em melhor qualidade em: https://github.com/fabioengel/TP2/blob/master/fig1.png

Na figura abaixo, o gráfico de barras relaciona a potência (transferência/atraso) com o número de janelas utilizado.

![](https://github.com/fabioengel/TP2/blob/master/fig2.png)
Observe em melhor qualidade em: https://github.com/fabioengel/TP2/blob/master/fig2.png

Percebe-se que ao utilizar os tamanhos fixos iguais a 12 ou 13 obtém-se maior nível de potência, 12.91.
 
## Exercı́cio de aquecimento B:

A lei de controle AIMD (Additive Increase Multiplicative Decrease) é um algoritmo de controle de congestionamento baseado em feedback. O controle de congestionamento do TCP é baseado na implementação deste algoritmo, utilizando uma janela e perdas de pacote como feedback de congestionamento. O emissor mantém uma janela de congestionamento o qual seu tamanho é o número de bytes que o emissor pode ter na rede a qualquer momento. O TCP ajusta o tamanho da janela de acordo com o AIMD, de modo que ao observar o congestionamento, por meio do esgotamento do timeout de pacote, reduz exponencialmente o tamanho da janela. Ao receber a confirmação do pacote (ACK) a janela é aumentada linearmente. Um conjunto de fluxos utilizando AIMD tende a convergir em relação ao uso do link. De maneira resumida, pode-se dizer que o AIMD opera deste modo:

Seja j o tamanho da janela utilizado:
* Se uma confirmação de pacote (ACK) é recebida, então: j = j + alfa
* Se um pacote precisa ser reenviado devido a um esgotamento do tempo limite (timeout), j = j/beta

Para avaliar o AIMD, utilizou-se distintos valores de alfa e beta, após alguns testes, verificou-se o impacto de sua utilização. Veja, por exemplo, os números a seguir:

![](https://github.com/fabioengel/TP2/blob/master/tab1.png)

Para os testes com o AIMD, utilizou-se o valor 13 para o tamanho da janela inicial, tal valor representa o melhor resultado obtido quando mantém-se fixo o tamanho da janela.

De modo incremental os valores de alfa e beta foram testados a fim de se obter os valores que maximizam a potência. A seguir, demonstra-se, ordenadamente, os valores obtidos em uma execução. É preciso informar que em diferentes testes, estes valores podem apresentar uma leve variação.

![](https://github.com/fabioengel/TP2/blob/master/tab2.png)

## Exercı́cio 3:

Para o terceiro exercício foram pesquisados algoritmos de controle de congestionamento com o objetivo de maximizar a potência (throughput/delay). Dentre os artigos fornecido pelas professora da disciplina, o artigo "Copa: Practical Delay-Based Congestion Control for the Internet" [1], destacou-se por sua explicação clara do algoritmo proposto, denominado Copa, por seu objetivo condizer com o objetivo do trabalho e por apresentar bons resultados em redes sem fio. Por estes motivos, optou-se por sua utilização. Conforme descrito no artigo, o Copa incorpora três ideias:
1 - Existência de uma taxa alvo, inversamente proporcional ao atraso de fila.
2 - Atualização do tamanho da janela que pode movê-lo para cima ou para baixo.
3 - Estratégia competitiva para competir bem com os fluxo de preenchimento de buffer.

Como já mencionado anteriormente, o artigo explica detalhadamente o algoritmo Copa, recomenda-se, portanto, sua leitura. De modo resumido, Copa inicia em modo slow-start, o qual implica no baixo crescimento do tamanho de janela de congestionamento utilizado. O comportamento permanece até que a taxa de transmissão estimada ultrapasse um limiar, fazendo com que o tamanho da janela seja reduzido.

No artigo são propostos dois modos distintos de operação:
* No modo padrão, delta = 0.5;
* No modo competitivo, delta é ajustado dinamicamente para corresponder à agressividade tipica de esquemas 
"buffer-filling", ou seja, que preenchem todo o buffer.

Delta corresponde a variável presente na função objetivo proposta. Esta variável determina o peso que se da ao atraso comparado ao throughput, quanto maior seu valor, maior a preferência por atrasos menores. A seguir, são demonstrados exemplos.

Utilizando um valor muito pequeno de delta, tal como 0.01 obtém-se amplo uso da largura de banda, entretanto, obtém-se também um alto valor de atraso. A figura abaixo, resultado de 30 execuções do algoritmo mostra este comportamento.

![](https://github.com/fabioengel/TP2/blob/master/fig3.png)
Observe em melhor qualidade em: https://github.com/fabioengel/TP2/blob/master/fig3.png

Ao aumentar o valor de delta, reduz-se o valor de atraso, transmite-se menos, porém o atraso também diminui. A figura abaixo também ilustra tal comportamento após 30 execuções utilizando o valor de delta igual a 0.3. O valor 0.5 também foi utilizado, porém, produziu um enorme número de erros na simulação ao elevar o atraso a até o programa travar.

![](https://github.com/fabioengel/TP2/blob/master/fig4.png)
Observe em melhor qualidade em: https://github.com/fabioengel/TP2/blob/master/fig4.png

O modo competitivo do algoritmo ajusta o valor de delta se encontra "competidores" no esquema "buffer-filling". Se o emissor estima a existência de uma fila "quase vazia" (atraso menor que 10% da taxa de oscilação dos últimos 4 RTTs) ele permanece no modo padrão, caso contrário, entra no modo competitivo (diminui delta). A implementação deste modo não apresentou ganho comparado à utilização do delta padrão fixo. A figura abaixo mostra o resultado de 30 execuções do algoritmo neste modo. O artigo não detalha como é feito este ajuste, decremental ou não, talvez por isto não foi possível obter um resultado melhor.

![](https://github.com/fabioengel/TP2/blob/master/fig5.png)
Observe em melhor qualidade em: https://github.com/fabioengel/TP2/blob/master/fig5.png

Informação Adicional:

Devido as dificuldades de implementação, foram necessárias algumas adaptações ao que encontra-se no artigo. Por exemplo, o valor de  RTT mínimo deve ser obtido por meio da observação de um longo período, entretanto, definiu-se na implementação que o RTT mínino é igual ao menor RTT obtido na confirmação dos pacotes à media em que eles chegam.
No segundo modo utilizado do algoritmo, o valor de delta foi decrementado de acordo com alguns testes realizados, uma vez que o artigo não deixa claro como ser feito.

Por fim, o melhor nível de potência obtido foi de 35.73, muito maior do que se ao utilizar um tamanho de janela fixo.

Referência

[1] Venkat Arun and Hari Balakrishnan. 2018. Copa: Practical Delay-Based Congestion Control for the Internet. In Proceedings of the Applied Networking Research Workshop (ANRW '18). ACM, New York, NY, USA, 19-19. DOI: https://doi.org/10.1145/3232755.3232783