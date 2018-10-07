# TP2
Este conteúdo refere-se ao Trabalho Prático 2, da disciplina de Gestão de redes do programa de pós-graduação em informática da UFPR.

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