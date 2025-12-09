# Bitácora del proyecto

En esta página se cargarán las bitácoras correspondientes al proyecto J5-Brazo Robotico Seguro. 

# Bitácoras

### Bitácora 12

*Fecha*: 29/11/2025
Integrante/s: Matías Lugarzo, Ian Forden Jones y Marina Cuello.

Descripción:

Durante esta jornada se realizaron mejoras significativas en el montaje y funcionamiento del brazo robótico. En primer lugar, se incorporó la protoboard para la distribución de la alimentación de 5V, reemplazando la tira de pines utilizada anteriormente. Este cambio permitió reducir notablemente el ruido eléctrico y mejorar la estabilidad general del sistema, especialmente durante el movimiento simultáneo de varios servomotores.

Gracias a esta mejora en la calidad de la alimentación, el comportamiento del brazo se volvió mucho más predecible y confiable, permitiendo avanzar con nuevas funcionalidades. Entre ellas, se implementó la función de “Home”, que posiciona cada servo en una configuración inicial segura y estandarizada al encender el sistema. Adicionalmente, se ajustaron configuraciones particulares para cada servo, incluyendo:

* Mapeos de ángulos propios según la calibración real de cada actuador.

* Adaptación de los valores mínimos y máximos de pulso según el comportamiento observado en pruebas.

Con estos ajustes, el brazo comenzó a responder de manera más precisa y consistente, lo que permitió realizar una nueva prueba completa del sistema.

Se adjunta a continuación un video de demostración del funcionamiento actual del brazo robótico:

[Video de demostración del funcionamiento](https://youtube.com/shorts/Rjk3TDZbhnE?si=yH-3rNW-NazGesKL)

### Bitácora 11

*Fecha*: 22/11/2025
*Integrante/s*: Matías Lugarzo, Ian Forden Jones y Marina Cuello.

#### *Descripción:*

En la fecha de hoy se realizó el primer intento de prueba del sistema completo conectando el firmware, la interfaz web y el brazo robótico físico. El objetivo era verificar el funcionamiento conjunto del control de servos, la lectura del potenciómetro y la detección de colisiones, ahora sobre el hardware real.

Sin embargo, durante las pruebas se detectaron problemas significativos de ruido eléctrico, ocasionados por la forma en que se estaba distribuyendo la alimentación a los servomotores. La fuente de 5V estaba conectada mediante una tira de pines, la cual no era adecuada para soportar las variaciones de corriente generadas por los servos. Esto produjo inestabilidad en las señales, movimientos erráticos y fallas intermitentes en el control.

Luego de analizar las causas del problema, se concluyó que la solución más efectiva consiste en trasladar toda la distribución de 5V a una protoboard, permitiendo:

* una mejor organización y contacto de las líneas de alimentación,

* reducción significativa del ruido,

* conexiones más firmes para cada servo,

* y un manejo más cómodo y seguro de los cables.

Este cambio también permitirá separar físicamente la alimentación del ESP32 del circuito de potencia, disminuyendo interferencias y mejorando la estabilidad general del sistema.

Con esta reestructuración se espera poder avanzar hacia una prueba funcional completa del brazo en la siguiente etapa.

### Bitácora 10

*Fecha*: 18/11/2025
*Integrante/s*: Matías Lugarzo, Ian Forden Jones y Marina Cuello.

#### *Descripción:*

En la jornada de hoy el grupo trabajó en la implementación del servidor web que permite visualizar y consultar en tiempo real la información generada por el módulo de cinemática y colisiones. Este avance hizo posible modelar las esferas del brazo robótico directamente desde el navegador, utilizando los datos JSON enviados por el ESP32.

Se desarrollaron y ajustaron las vistas necesarias para representar gráficamente los eslabones y las esferas correspondientes a cada uno de ellos, verificando que las posiciones globales coincidieran con los resultados obtenidos en la simulación de Python. También se realizaron varias mejoras visuales, como la organización de la escena, la escala del modelo y la representación del estado de colisión.

Además, se incorporó una interfaz de control web, la cual permite observar en tiempo real los ángulos actuales, el servo seleccionado y el estado del sistema. Esta interfaz sienta las bases para integrar posteriormente comandos remotos para el control del brazo.

Con estas herramientas, se logró establecer un puente entre el firmware del ESP32 y una visualización accesible desde cualquier navegador, facilitando las pruebas sin necesidad de operar directamente el hardware.

El próximo paso consiste en conectar el brazo robótico físico y validar el funcionamiento completo del sistema, verificando que la detección de colisiones, la cinemática y el control de servos se comporten correctamente en condiciones reales de operación.

### Bitácora 9

*Fecha*: 8/11/2025
*Integrante/s*: Matías Lugarzo, Ian Forden Jones y Marina Cuello.

#### *Descripción:*  

En el día de la fecha los integrantes del grupo se reunieron para trabajar en la transcripción completa del modelo de cinemática y colisiones, originalmente desarrollado en Python, hacia una implementación íntegramente en lenguaje C.

El objetivo principal de la jornada fue asegurar que todas las funciones y estructuras utilizadas en la simulación —matrices de transformación, cálculos de esferas, detección de colisiones y manejo de vectores— pudieran replicarse correctamente en C, teniendo en cuenta las restricciones propias del lenguaje, tales como el manejo manual de memoria y la ausencia de librerías matemáticas de alto nivel.

Durante el encuentro se revisó cada módulo del simulador original (configuración, álgebra lineal, cinemática y utilidades), reescribiendo su lógica y verificando que los resultados numéricos coincidieran con los obtenidos previamente en Python. Se realizaron diversas pruebas utilizando ángulos fijos y configuraciones controladas, con el fin de validar la correspondencia entre ambas implementaciones.

Finalmente, se alcanzó el objetivo previsto: la migración completa del sistema desde Python a C quedó finalizada, permitiendo integrar el modelo matemático al firmware del ESP32.

#### *Siguientes pasos:*

- Implementar una visualización a través de un servidor web, de manera tal que pueda observarse la pose del brazo en tiempo real y validar el funcionamiento del sistema antes de conectarlo al brazo físico.

### Bitácora 8

*Fecha*: 1/11/2025
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

#### *Descripción:*  

En el día de la fecha los integrantes del grupo se reunieron presencialmente para implementar, en Python, una maqueta del modelo de colisiones que luego debería ser implementado en C.

En primer lugar, se priorizó el entendimiento y la visualización de la simulación, para la verificación del funcionamiento correcto del sistema de colisiones.

Se comenzó definiendo una pequeña cantidad de esferas y eslabones. Luego, se le aplicaron rotaciones sobre los eslabones para luego, en cada iteración, medir distancias entre esferas y analizar si los cálculos y verificaciones eran correctos.

En el apartado gráfico de la simulación, cuando dos esferas poseen una distancia entre ellas (entre sus centros) menor o igual al umbral de seguridad, ambas se colocan en ROJO. Por otro lado, para las juntas de los eslabones se los grafico con esferas separadas por una línea interlineada. 

Una vez definida las principales funciones del sistema, se procedió a modularizar en archivos separados, separando en cada uno de ellos los métodos cuya responsabilidad es compartida (archivo de configuración, archivo relacionado al algebra lineal, archivo relacionado a la visualización, etc..)

Por último, se adicionó la función que comprueba, antes de realizar un movimiento, si el ángulo próximo sobrepasará los límites físicos propios de cada servo.

[Video de simulación de sistema de anticolisión](https://youtu.be/7zHoijEd5OM)

#### *Siguientes pasos:*

- Adicionar las matrices de transformación definidas en el Informe de Avance.

---

### Bitácora 7

*Fecha*: 25/10/2025
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

#### *Descripción:*  

En el día de la fecha los integrantes del grupo se reunieron presencialmente para realizar la primera prueba integral de todos los componentes que conforman el sistema:

- 5 servos
- 2 pulsadores
- 1 potenciómetro
- esp32
- tira de pines (reacondicionada)

En principio, para mayor comodidad, se utilizó una protoboard donde allí se conectaron los dos pulsadores + la alimentación (vin) y GND de la esp32. Por otro lado, los servos se conectaron a la tira de pines reacondicionada y luego los pines correspondientes a la esp32.

En la primera prueba se observó una gran presencia de ruido eléctrico entre todos los servos. Se optó, en primera instancia, cambiar los pines seleccionados para los servos en la esp32. Si bien hubo cambios, no fueron sustanciales.

Los cambios realizados fueron:

- Servo Nro 1 -> GPIO26 
- Servo Nro 2 -> GPIO19 
- Servo Nro 3 -> GPIO25 
- Servo Nro 4 -> GPIO18 
- Servo Nro 5 -> GPIO23

La mejora sustancial ocurrió cuando decidimos intercalar la conexión de los servos en la tira de pines: observamos que al hacer esto, el ruido entre servos disminuyó considerablemente. 

Otra cosa que se observo fue que existen pines que poseen que directamente no funcionan cuya razón se desconoce.
En conclusión, la mejor configuración para tener un comportamiento aceptable de los servos consiste en intercalar la conexión de los servos en la tira de pines; pero si se hace esto, existe un servo que no funciona debido a los pines restantes que

- O adicionan ruido eléctrico excesivo.

- O no funcionan.

[Video de la prueba integral](https://www.youtube.com/watch?v=pcxWtYQdcBc)

Es por esto, que se sugirió al profesor a cargo:

- Avanzar con el proyecto, diseñando el sistema anticolisiones y la representación 3d con un grado menos de libertad, y asignarle dicho "servo que no funciona" a la muñeca del brazo robótico.

- Solicitar al docente que se extienda la tira de pines, con la necesidad de entregar la fuente y soldar (nuevamente).


#### *Siguientes pasos:*  

- Construir la matriz de colisiones

- Construir el algoritmo encargado de realizar la detección de colisiones

- Comenzar con el diseño de la interfaz web, averiguar cómo se debe levantar una página web desde la ESP32, etc...

---


### Bitácora 6

*Fecha:* 18/10/2025  
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

*Descripción:*  

En esta ocasión se realizó el mapeo de los límites de los servomotores, utilizando un código de prueba diseñado para determinar los valores de pulso mínimos y máximos (en microsegundos) que corresponden a los ángulos de 0° y 180° de cada servo.

La prueba fue satisfactoria, logrando obtener el mapeo correcto en cuatro de los cinco servos disponibles. Durante el procedimiento se detectó que uno de los servos se encontraba defectuoso y no respondió a los pulsos aplicados.

Si bien el mapeo permitió identificar los rangos operativos de cada servo, surgió una problemática relacionada con el eje de referencia angular: al establecer un ángulo de referencia global de 0°, se observó que el ángulo físico real no coincide entre los servos, es decir, cada uno posee un desplazamiento inicial diferente respecto al eje común.
Por lo tanto, el siguiente paso será analizar cómo compensar estas diferencias mediante ajustes de offset o calibración individual por servo, de modo que todos compartan un mismo cero angular de referencia.

Resultados obtenidos:

- Servo Nº 1

  - SERVO_MIN_US = 400 → 0° (posición real ≈ 315°)

  - SERVO_MAX_US = 2600 → 180° (posición real ≈ 135°)

- Servo Nº 2

  - SERVO_MIN_US = 400 → 0° (posición real ≈ 45°)

  - SERVO_MAX_US = 2600 → 180° (posición real ≈ 225°)

- Servo Nº 3

  - SERVO_MIN_US = 500 → 0° (posición real ≈ 0°)

  - SERVO_MAX_US = 2600 → 180° (posición real ≈ 180°)

- Servo Nº 4

  - SERVO_MIN_US = 400 → 0° (posición real ≈ 90°)

  - SERVO_MAX_US = 2200 → 180° (posición real ≈ 270°)

- Servo Nº 5: No funcional.

---


### Bitácora 5

*Fecha:* 10/10/2025  
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

*Descripción:*  

El grupo se reunió en forma presencial para probar el conexionado propuesto previamente, representado utilizando el software Proteus.
Los dispositivos/elementos que se probaron conectar fueron los siguientes:

- Potenciómetro

- Servo

- ESP32

Conclusiones obtenidas:

- Hubo exito en el mapeo de la señal analógica brindada por el potenciómetro con el ángulo que, en teoria, debería representar.

- La experiencia en cuanto a la manipulación del potenciómetro no fue del todo buena en cuanto a comodidad, se plantea la posibilidad (dependiendo del presupuesto) de adquirir otro con conexionado más sencillo (ó cómodo). 

- En un primer caso, se conectó solamente la ESP32 con el potenciómetro para analizar qué mediciones daba; las salidas fueron correctas, y no hubo ruido en la señal. 

- En un segundo caso, se conectó un servo, el potenciómetro y la esp32: en este caso, el servo era alimentado por la fuente externa mientras que el potenciómetro era alimentado por la esp32 y esta última por el cable micro-usb. 

  Este caso, dio como resultado lo siguiente: uno de los servos no funciona (el mismo fue marcado con cinta aisladora para mostrarle al docente a cargo del proyecto).

  Cuando se eligió un servo funcional, se testeó la comunicación entre los 3 dispositivos y nos dió dos conclusiones muy importantes:

   - Existe mucho ruido en la señal del potenciómetro una vez que los 3 dispositivos se encuentran conectados a la vez.
  
   - (Esperable) Si bien el datasheet del servo indica un determinado ancho de pulso para un determinado ángulo, debido a que los mismos son genéricos, se vió que no necesariamente el máximo de ancho de pulso indicado en la documentación equivale al máximo angulo que puede moverse el servo.

     Esto se predijo anteriormente, y surge ahora la posibilidad de tener que testear cual es el máximo de cada uno de los servos con los que se cuenta para que todos puedan moverse en su totalidad. 

- En un tercer caso, se utilizó un codigo en el cual incluian filtros sencillos que lograban minimizar el ruido del servo de manera considerable, procesando las señales de salida del potenciómetro.

  Este código, se pudo probar poco debido a que hubo un problema desconocido que resultó en el sobrecalentamiento de los cables de la fuente provista por la cátedra. La tira de pines que era utilizada para alimentar y sincronizar el GND de todos los dispositivo quedó inutilizable. No se pudieron seguir con las pruebas.

  En cuanto al sobrecalentamiento de los cables, se estima que pudo haber sido por alguna de las siguientes razones:

    - soldadura de los cables directos de la fuente al protoboard.

    - puede haber ocurrido que, debido a la cercania de los pines soldados de la protoboard + algun cable utilizado para conectar alguno de los dispositivos no quedó bien ajustado haya producido algún tipo de sobrecalentamiento.

    - por último, se sospecha de la posibilidad de que el servo haya sobre exigido a la fuente. 
    
Pasos a seguir

* Utilizar otra protoboard, más sencilla como las utilizadas en los circuitos comunes con MCUs.

* Volver a probar, una vez solucionado el tema de la alimentación, el código con los filtros de la señal del potencíometro.

* Aislar los cables sobrecalentados de la fuente. Utilizar otros cables ó ver la posibilidad de utilizar una batería portátil. 


---

### Bitácora 4

*Fecha:* 9/10/2025  
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

*Descripción:*  
En el día de la fecha se asistió a la clase práctica de la materia y se realizaron una serie de consultas.
Entre ellas, se obtuvo la siguiente información:

- Se debe modificar el gráfico planteado para los ejes de cada servo para que el eje de rotación de cada uno de ellos sea sobre el eje Z. 

- Es importante recordar que las traslaciones del eje de un servo sobre el anterior. La medida de los eslabones serán consideradas como distancias entre ejes y las mismas deben ser descompuestas sobre sus ejes correspondiente. 

- Se debe identificar a un plano z = 0 que sera el piso o superficie, y dentro del sistema anticolisiones se deberá verificar que la posición de x esfera contra ese plano no debe ser menor a su radio (particularmente, la esfera de la pinza). 

- El uso de servos implica la necesidad de mapear los ángulos con ancchos de pulso. Debido que para este proyecto se cuenta con servos genéricos, que difieren entre sí, surge la posibilidad de mapear cada uno de los servos (y no poder realizar un mapeo general). Se debe investigar qué tanto difieren entre sí y que tanto vale la pena realizar este mapeo individual. 

- Se debe recordar que el movimiento de los servos mediante el potenciómetro comenzará a activarse/detectarse una vez que la perilla del potenciómetro se "sincronice" con el ángulo actual del servo activo.

- Por sugerencia del docente a cargo, se recomendó en vez de determinar qué pares de esferas son probables a colisionar, determinar **pares de eslabones** con probabilidad para colisionar; a partir de ahi, se realizará el computo necesario para detectar si hubo o no colisión.

Pasos a seguir:

- Realizar los cambios al sistema de anticolisiones propuestos, asi ya se puede contar con las matrices de transformación correspondientes.

- Conectar un potenciómetro y un servo con el MCU para familiarizarse con las medidas que el primero brinda. 

---

### Bitácora 3

*Fecha:* 7/10/2025  
*Integrante/s:* Matías Lugarzo, Ian Forden Jones y Marina Cuello.  

*Descripción:*  
En esta instancia se avanzó en el diseño del esquema de conexiones eléctricas entre el microcontrolador ESP32 y los componentes del brazo robótico.  
El objetivo fue representar de forma clara y ordenada la arquitectura de conexión, considerando tanto los aspectos de alimentación como de control y sensado.  

Se creó un esquema detallado en Proteus, donde se definieron las líneas de alimentación de 5 V, la distribución de GND y la asignación de pines del ESP32 para cada elemento del sistema.  
El diseño incluye:  
- Cinco servomotores SG90 conectados a pines PWM del ESP32 (GPIO 2, 4, 5, 18 y 19).  
- Un potenciómetro vinculado al pin analógico GPIO 34, utilizado para el control de ángulo del servo activo.  
- Dos pulsadores externos conectados a los pines GPIO 12 y 14, para la selección de servo.  
- Una pinera central de distribución de 5 V y GND que facilita el cableado limpio de los servos y mejora la organización del circuito.
- Los servos y la ESP32 se alimentan desde una fuente externa de 5 V / 8 A. Ambos circuitos comparten un GND común para mantener una referencia estable.

Este avance permitió dejar completamente definida la **arquitectura eléctrica del brazo robótico**, la cual servirá como base para el conexionado físico y la programación del firmware de control.

Pasos a seguir:  
- Realizar el conexionado físico según el esquema elaborado.  
- Comenzar la programación de control de servos y lectura de potenciómetro.  
- Verificar la estabilidad de la alimentación y las señales PWM en el montaje real.

Se adjunta imagen del conexionado montado en Proteus.
<img width="1316" height="703" alt="image" src="https://github.com/user-attachments/assets/b37e118c-e1e0-4980-9e1a-7671128c3313" />

---

### Bitácora 2

*Fecha*: 26/9/2025

*Integrante/s*: Matias Lugarzo, Ian Forden Jones y Marina Cuello.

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

*Integrante/s*: Matias Lugarzo, Ian Forden Jones y Marina Cuello.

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