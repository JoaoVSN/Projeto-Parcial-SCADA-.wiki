A construção de um software que integre o circuito ao SCADA é bem simples. No nosso caso, indicamos os dados que desejávamos monitorar monitorar em __holding registers__. 
Por exemplo, para ler o potenciômetrona, conectado na porta A2, deixamos : `holdingRegs[POTENCIOMETRO_VAL] = analogRead(A2);`
A ordem dos registradores declarados é importante. Ao adicionar um componente a ser monitorado um dos parâmetros é o seu OFFSET, que corresponde a qual holding register ele está associado.

O código abaixo pode ser adaptado para a inclusão de quaisquer componentes viáveis ao microcontrolador e reconhecíveis pelo ScadaBR.
![](http://imgh.us/code1.png)
![](http://imgh.us/code4.png)
![](http://imgh.us/code3.png)



