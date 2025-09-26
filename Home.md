# Bitácora del proyecto

En esta página se cargarán las bitácoras correspondientes al proyecto J5-Brazo Robotico Seguro. 

# Bitácoras

### Bitácora 2

*Fecha*: 26/9/2025

*Integrante/s*: Matias Lugarzo, Ian Forden y Marina Cuello.

*Descripción*: Se avanzó en la investigación sobre el modelado del brazo robótico. Se identificó que para aplicar Cinemática Directa existen dos enfoques: el modelo geométrico y el modelo de Denavit–Hartenberg (DH), basado en matrices homogéneas. Dado que el brazo diseñado es de 5 grados de libertad, se optó por emplear el modelo DH para obtener la posición y orientación del efector final.

Luego de definir el modelo, se armó el prototipo físico del brazo robótico, y se identificaron sus articulaciones y grados de libertad:
* Rotación de la base
* Movimiento de brazo
* Movimiento de antebrazo
* Movimiento de muñeca
* Rotación de muñeca

Pasos a seguir:
* Medir parámetros geométricos (Longitudes y Angulos)
* Definir sistemas de coordenadas (Realizar esquema con el mismo) 
* Armar la tabla DH y construir las matrices elementales

Dudas:
1. ¿El modelo DH debería utilizarse exclusivamente para describir el movimiento, y el modelo geométrico para implementar validaciones de seguridad (como prevención de colisiones), o basta con emplear únicamente el modelo DH?
2. ¿Dónde ubicamos exactamente el sistema de referencia 0 (base)? ¿En el eje de giro del servo de la base o en el centro de la base de soporte?
3. ¿Cómo definimos el sistema de referencia del efector final? ¿En el centro, en la punta, en la mordaza?
4. ¿Qué rango angular real tiene cada servo en el montaje (no siempre son los 180° completos)?
5. ¿Cómo reflejar esos límites en el modelo matemático?
---

### Bitácora 1

*Fecha*: 18/9/2025

*Integrante/s*: Matias Lugarzo, Ian Forden y Marina Cuello.

*Descripción*

- En el día de hoy se recibieron los materiales que se utilizarán a lo largo del proyecto. Entre ellos se encuentran las piezas del brazo robótico, los servos, la fuente de alimentación, el microcontrolador ESP32, dos pulsadores y un potenciómetro. A continuación, se adjuntan fotos de los mismos.

![1](https://github.com/user-attachments/assets/494cf614-7011-446b-840a-56b9efc4636a)
![2](https://github.com/user-attachments/assets/c332ebd0-5569-4373-8990-b70715c09bc9)
![3](https://github.com/user-attachments/assets/310258b4-ffdd-4b5e-91a0-7f9df016a0eb)
![4](https://github.com/user-attachments/assets/f37ae35f-7803-49b6-b497-a728c6e4b700)

- Tras una primera revisión, se evaluó la posibilidad de adquirir un nuevo potenciómetro y dos pulsadores adicionales para facilitar el armado.

- Durante la clase se realizó un montaje provisorio del brazo con el fin de comprender mejor su estructura.

- Como próximo paso, se continuará con la investigación del montaje para identificar posibles dificultades, como por ejemplo piezas demasiado ajustadas que podrían afectar el funcionamiento de los servos. 

- Se consultó al docente y se obtuvo la siguiente información:

  - El microcontrolador no debe estar montado en el brazo. 

  - El largo del cable debería ser suficiente para que el brazo pueda realizar los movimientos sin enredarse. 

  - En cuanto a posibles picos de tensión por forcejeos de los servos, la fuente soporta 16A.

---