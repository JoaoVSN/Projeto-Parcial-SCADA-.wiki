O desenvolvimento do projeto foi principalmente realizado em cinco datas onde os estudantes se encontraram no laboratório. 
Progressos menores ocorreram trabalhando com o projeto em casa e em datas anteriores.
Segue o histórico de avanços e dificuldades encontradas durante a implementação:

# (28/01/2017)
+ Avanços: Instalamos o ScadaBR e o JDK necessário nos nossos notebooks. Também vimos a série de vídeos que usamos como tutorial para a integração com o Scada: [Tutorial ScadaBR ](https://www.youtube.com/playlist?list=PLbh4Rl3CpRRTS3WfAZF5dciFABuYxpQuj)

![](http://imgh.us/scadautube.png)


# (04/02/2017)
+ Avanços: Escolha do circuito a ser implementado (definição do esquemático), primeira implementação na placa. 
+ Dificuldades: Falta do sensor de corrente fez que a implementação ainda não fosse completamente funcional.Além disso a impossibilidade de instalar o ScadaBR nos computadores do laboratório impediu que trabalhássemos no código.

(Entre essas datas foi feito o commit do Esquemático + Projeto)

# (08/02/2017)
+ Avanços: O sensor de corrente foi adicionado ao circuito, adicionamos o display "LCD Grove Backlight 2.0" e iniciamos o trabalho no código incluindo a biblioteca Modbus Slave (biblioteca usada para a comunicação de dados utilizado em sistemas de automação industrial).
+ Dificuldades: Não foi possível iniciar a integração com o ScadaBR já que estavamos sem nossos notebooks na ocasião.
![](http://cfile22.uf.tistory.com/image/215BF03B54D87BF11BBC8F)
 
# (11/02/2017)
+ Avanços: Primeira versão funcional do código integrador com a plataforma ScadaBR, primeiro contato com o sotware de monitoramento, certificou-se que o sensor de corrente funcionava da maneira correta.
+ Dificuldades: Problemas com o uso do [Apache Tomcat](http://tomcat.apache.org/) (necessário para iniciar o Scada) com a internet do laboratório. O Arduino não era encontrado pelo ScadaBR.


# (15/02/2017)
+ Avanços: Integração do circuito com o ScadaBR e análise da ferramenta.
+ Dificuldades: Problema com a porta analógia (A0) do Arduino que utilizamos. No Arduino MEGA 2560 foi necessário alterar o tempo de timeout do Scada para achar o Arduino na porta USB para 1000ms (foi necessário para que o ScadaBR reconhecesse, o tempo default de timout é 500ms). Correção de pequenos erros no código. Após finalmente começar a análise da corrente pelo sensor (funcionava como o esperado) um erro com a fonte queimou o componente. A análise do circuito e da ferramenta ficaram mais pobres/triviais que o planejado com a perda do sensor.
![](http://imgh.us/20170215_154843.jpg)
![](http://imgh.us/20170215_152551.jpg)