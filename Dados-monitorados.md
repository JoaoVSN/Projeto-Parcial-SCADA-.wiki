Os dados que monitoramos através do SCADA provinham de três componentes: Um sensor de corrente, um potênciometro, e um botão (push-button). Cada um desses dados foi salvo em diferentes holding registers que eram então lidos pela plataforma SCADA.

A partir do SCADA você cria uma estrutura de datos (datasheet) no qual você indicará em qual intervalo de tempo quer a análise dos dados, o tipo de placa/arquitetura que está sendo monitorada e por fim adiciona quais componentes quer analisar. 
A nossa análise foi feita em cima de 3 componentes: um sensor de corrente, um potênciometro, e um botão (push-button).

**Os três componentes sendo monitorados e seus valores atuais:**
![](http://imgh.us/20170215_154948.jpg)


**Gráfico mostra as bordas de subida (ligado/desligado) do botão:**
![](http://imgh.us/20170215_155330.jpg)

**Histórico de estado do botão, com horários**
![](http://imgh.us/20170215_155336.jpg)

O software permite analisar diferentes componentes como diferentes tipos (inteiro, binário, float, etc), diferentes espaços de tempo, correlacionar dados, gerar relatórios, etc.
_Devido a um erro aconteceu a perda de um componente (sensor de corrente) enquanto analisávamos os dados. Instantaneamente percebemos a queima do sensor devido aos valores passados na tela e o gráfico da análise do sensor antes e depois do acidente._