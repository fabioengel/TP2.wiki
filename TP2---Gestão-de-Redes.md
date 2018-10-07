Exercı́cio de aquecimento A:

Ao aumentar o tamanho da janela, obtém-se maior throughput, entretanto, aumenta-se também o atraso. Testes iniciais mostraram que um tamanho pequeno da janela, entre 10 e 15, maximiza a potência (relação taxa de transferência/atraso). Os testes iniciais mostraram também pouquíssima variação sobre o atraso obtido, algo em torno de 4 ms entre as execuções. Por este motivo, optou-se por executar 5 vezes a simulação para cada tamanho de janela selecionado e tomar sua média. Foram adotados os seguintes tamanhos: 
'1' '2' '3' '4' '5' '6' '7' '8' '9' '10' '11' '12' '13' '14' '15' '16' '17' '18' '19' '20' '22' '24' '26' '28' '30' '40' '50' '60' '70' '80' '90' '100' '110' '120' '130' '140' '150' '160' '170' '180' '190' '200' '220' '240' '280' '300' '350'


O gráfico a seguir exibe a relação entre throughput/atraso no qual cada ponto representa o valor médio obtido por meio das 5 execuções para cada tamanho de janela.


Na figura abaixo, o gráfico de barras relaciona a potência (transferência/atraso) com o número de janelas utilizado. Percebe-se que ao utilizar os tamanhos fixos iguais a 12 ou 13 obtém-se maior nível de potência, 12.91.
 
Exercı́cio de aquecimento B:

A lei de controle AIMD (Additive Increase Multiplicative Decrease) é um algoritmo de controle de congestionamento baseado em feedback. O controle de congestionamento do TCP é baseado na implementação deste algoritmo, utilizando uma janela e perdas de pacote como feedback de congestionamento. O emissor mantém uma janela de congestionamento o qual seu tamanho é o número de bytes que o emissor pode ter na rede a qualquer momento. O TCP ajusta o tamanho da janela de acordo com o AIMD, de modo que ao observar o congestionamento, por meio do esgotamento do timeout de pacote, reduz exponencialmente o tamanho da janela. Ao receber a confirmação do pacote (ACK) a janela é aumentada linearmente. Um conjunto de fluxos utilizando AIMD tende a convergir em relação ao uso do link. De maneira resumida, pode-se dizer que o AIMD opera deste modo:

Seja j o tamanho da janela utilizado:
* Se uma confirmação de pacote (ACK) é recebida, então: j = j + alfa
* Se um pacote precisa ser reenviado devido a um esgotamento do tempo limite (timeout), j = j/beta

Para avaliar o AIMD, utilizou-se distintos valores de alfa e beta, após alguns testes, verificou-se o impacto de sua utilização. Veja, por exemplo, os números a seguir:

![](https://github.com/fabioengel/TP2/blob/master/tab1.png)

Alfa Beta Throughput (Mbps) Atraso (ms) Potência
1    1    5.03              56546.00    0.09
1    2    0.45              105.00      4.29
1    3    0.23              108.00      2.13
1    4    0.23              108.00      2.13
1    5    0.23              109.00      2.11
1    6    0.23              109.00      2.11
1    7    0.23              110.00      2.09
1    8    0.23              109.00      2.11
2    1    5.03              90811.00    0.06
2    2    0.87              106.00      8.21
2    3    0.66              104.00      6.35
2    4    0.45              105.00      4.29
2    5    0.45              102.00      4.41
2    6    0.45              103.00      4.37
2    7    0.45              104.00      4.33
2    8    0.45              105.00      4.29
3    1    5.04              102364.00   0.05
3    2    1.26              116.00      10.86
3    3    0.87              107.00      8.13
3    4    0.87              105.00      8.29
3    5    0.66              103.00      6.41
3    6    0.56              103.00      5.44
3    7    0.66              103.00      6.41
3    8    0.66              103.00      6.41

Para os testes com o AIMD, utilizou-se o valor 13 para o tamanho da janela inicial, tal valor representa o melhor resultado obtido quando mantém-se fixo o tamanho da janela.

De modo incremental os valores de alfa e beta foram testados a fim de se obter os valores que maximizam a potência. A seguir, demonstra-se, ordenadamente, os valores obtidos em uma execução. É preciso informar que em diferentes testes, estes valores podem apresentar uma leve variação.
