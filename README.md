# Fuente simétrica variable (0 a 30V)

## Componentes

R1 = R2 = 10kΩ <br>
Op. Amp. UA741 <br>
Q1 = TIP41 <br>
Q2 = TIP127 <br>
D1 = D2 = 1N4001 <br>
R4 = R5 = 5.6kΩ <br>
C1 = 47 µF <br>
C2 = 1000 µF <br>

## Esquematico
<img src="imagenes\esquematico_fuente_simetrica.jpg" alt="esquematico_fuente_simetrica" width="65%"><br>

## Funcionamiento

1)	El 741 trabaja como comparador. <br>
2)	La salida del op.amp. va a las bases de los transistores que conviene que sean iguales TIP120 y TIP125. En caso de no tener TIP120 se puede usar TIP45 que soporta 5A. <br>
3)	R4 = R5 son resistencias polarizadoras de base de transistores. <br>
4)	Los diodos son diodos de polarización que mantienen estables a Q1 y Q2. <br>
5)	C1 de 47 µF es para que el voltaje sea lo más estable posible. <br>
6)	C2 filtro de voltajes espurios. <br>
7)	Feedback: Amplificación de error viendo desde op.amp. Av=1+R3/R2=2.2. <br>
8)	Etapa de salida: Resistencias de limitación en push-pull. Ib_lim = 6V/5.6k = 1mA aprox. (ok con datasheet). <br>


## Imagenes
<img src="imagenes\pcb_fuente_simetrica.jpeg" alt="pcb_fuente_simetrica" width="65%"><br>
<img src="imagenes\pcb_fuente_simetrica_final.jpeg" alt="pcb_fuente_simetrica_final" width="65%"><br>
