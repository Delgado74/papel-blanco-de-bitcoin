# Bitcoin: Un sistema de efectivo electrónico peer-to-peer

**Satoshi Nakamoto**  
satoshin@gmx.com  
www.bitcoin.org  

---

## Resumen

Una versión puramente peer-to-peer de dinero en efectivo electrónico permitiría que los pagos en línea se envíen directamente de una parte a otra sin pasar por una institución financiera.  
Las firmas digitales proporcionan parte de la solución, pero los principales beneficios se pierden si se necesita un tercero de confianza para evitar el doble gasto.  

Proponemos una solución al problema del doble gasto utilizando una red peer-to-peer.  
La red marca las transacciones con una marca de tiempo al colocarlas en una cadena continua de prueba de trabajo basada en hash, formando un registro que no puede ser cambiado sin rehacer la prueba de trabajo.  
La cadena más larga no solo sirve como prueba de la secuencia de eventos presenciados, sino que también prueba que provino del mayor grupo de poder de CPU.  

Mientras la mayoría del poder de CPU esté controlado por nodos que no cooperan para atacar la red, ellos generarán la cadena más larga y superarán a los atacantes.  
La red en sí requiere una estructura mínima.  
Los mensajes se transmiten bajo el principio de “mejor esfuerzo”, y los nodos pueden entrar y salir de la red a voluntad, aceptando la cadena más larga como prueba de lo que ocurrió mientras estaban desconectados.

---

## 1. Introducción

El comercio en Internet se ha convertido en algo casi rutinario, confiando casi exclusivamente en instituciones financieras que actúan como terceros de confianza para procesar pagos electrónicos.  
Aunque el sistema funciona bien para la mayoría de las transacciones, aún sufre las debilidades inherentes al modelo basado en la confianza.  

Las transacciones completamente irreversibles no son realmente posibles, ya que las instituciones financieras no pueden evitar resolver disputas.  
El costo de la mediación aumenta los costos de transacción, limitando el tamaño mínimo práctico de la transacción y eliminando la posibilidad de pequeñas transacciones casuales.  

Además, existe un costo más amplio en la pérdida de la capacidad de hacer pagos irreversibles para servicios irreversibles.  
Con la posibilidad de reversión, la necesidad de confianza se extiende.  
Los comerciantes deben desconfiar de sus clientes, molestándolos con más información de la necesaria.  
Un cierto porcentaje de fraude es aceptado como inevitable.  
Estos costos e incertidumbres del pago pueden evitarse en persona usando moneda física, pero no existe ningún mecanismo para realizar pagos a través de un canal de comunicación sin una parte confiable.

Lo que se necesita es un sistema de pago electrónico basado en pruebas criptográficas en lugar de confianza, que permita que dos partes dispuestas realicen transacciones directamente entre sí sin necesidad de un tercero de confianza.  
Las transacciones que son computacionalmente imposibles de revertir protegerían a los vendedores del fraude, y los mecanismos de protección de rutina podrían implementarse fácilmente para proteger a los compradores.  

En este trabajo, proponemos una solución al problema del doble gasto utilizando una red peer-to-peer distribuida.  
La red marca las transacciones con una marca de tiempo al colocarlas en una cadena continua de prueba de trabajo basada en hash, formando un registro que no puede ser cambiado sin rehacer la prueba de trabajo.  
La cadena más larga no solo sirve como prueba de la secuencia de eventos presenciados, sino que también prueba que provino del mayor grupo de poder de CPU.  
Mientras la mayoría del poder de CPU esté controlado por nodos que no cooperan para atacar la red, ellos generarán la cadena más larga y superarán a los atacantes.  

---

## 2. Transacciones

Definimos una moneda electrónica como una cadena de firmas digitales.  
Cada propietario transfiere la moneda al siguiente firmando digitalmente un hash de la transacción anterior y la clave pública del siguiente propietario, y añadiéndolo al final de la moneda.  
El beneficiario puede verificar las firmas para verificar la cadena de propiedad.

El problema, por supuesto, es que el beneficiario no puede verificar que uno de los propietarios no haya gastado la moneda dos veces.  
Una solución común es introducir una autoridad central confiable, o casa de la moneda, que verifique cada transacción en busca de doble gasto.  
Después de cada transacción, la moneda debe devolverse a la casa de la moneda para emitir una nueva moneda, y solo las monedas emitidas directamente por la casa de la moneda se confían en que no fueron gastadas dos veces.  
El problema con esta solución es que todo el destino del sistema monetario depende de la empresa que gestiona la casa de la moneda, y cada transacción debe pasar por ella, al igual que un banco.

Necesitamos una manera en que el beneficiario sepa que los propietarios anteriores no firmaron ninguna transacción anterior.  
Para nuestro propósito, la primera transacción es la que cuenta, así que no nos importa los intentos posteriores de doble gasto.  
La única manera de confirmar la ausencia de una transacción es estar al tanto de todas las transacciones.  
En el modelo basado en la casa de la moneda, esta era la autoridad central que estaba al tanto de todas las transacciones y decidía cuál llegó primero.  
Para lograr esto sin un tercero de confianza, las transacciones deben hacerse públicas [1], y necesitamos un sistema en el que los participantes estén de acuerdo en un único historial del orden en que fueron recibidas.  
El beneficiario necesita pruebas de que, en el momento de cada transacción, la mayoría de los nodos aceptaron que fue la primera recibida.

---

## 3. Servidor de marcas de tiempo

La solución que proponemos comienza con un servidor de marcas de tiempo.  
Un servidor de marcas de tiempo funciona tomando un bloque de elementos a marcar con el tiempo y publicando el hash de ellos ampliamente, como en un periódico o en un post de Usenet [2-5].  
La marca de tiempo demuestra que los datos debieron haber existido en ese momento, obviamente, para entrar en el hash.  
Cada marca de tiempo incluye la marca de tiempo anterior en su hash, formando una cadena, con cada marca de tiempo adicional reforzando las anteriores.

---

## 4. Prueba de trabajo

Para implementar un servidor de marcas de tiempo distribuido en una base peer-to-peer, necesitaremos usar un sistema de prueba de trabajo similar al de Hashcash de Adam Back [6], en lugar de en los periódicos o publicaciones de Usenet.  

La prueba de trabajo involucra escanear por un valor que, cuando se hash con SHA-256, el hash comienza con un número de bits cero.  
El trabajo promedio requerido es exponencial en el número de bits cero requeridos y puede verificarse ejecutando un solo hash.  

Para nuestra red de marcas de tiempo, implementamos la prueba de trabajo incrementando un nonce en el bloque hasta que se encuentre un valor que produzca el hash requerido.  
Una vez que se ha realizado el esfuerzo de CPU para satisfacer la prueba de trabajo, el bloque no puede cambiarse sin rehacer el trabajo.  
A medida que se agregan bloques posteriores después de él, el trabajo para cambiar el bloque incluiría rehacer todos los bloques posteriores.

La prueba de trabajo también resuelve el problema de determinar la representación en la toma de decisiones mayoritaria.  
Si la mayoría estuviera basada en un voto por dirección-IP-una, podría ser subvencionada por cualquiera que sea capaz de asignar muchos IPs.  
La prueba de trabajo esencialmente es un CPU-un voto.  
La mayoría de las decisiones se representa por la cadena más larga, que tiene el mayor esfuerzo de prueba de trabajo invertido en ella.  
Si la mayoría de la potencia de CPU es controlada por nodos honestos, la cadena honesta crecerá más rápido y superará cualquier cadena competidora.  

Para modificar un bloque pasado, un atacante tendría que rehacer la prueba de trabajo del bloque y de todos los bloques posteriores, y luego alcanzar y superar el trabajo de los nodos honestos.  
Mostraremos más adelante que la probabilidad de un atacante exitoso disminuye exponencialmente con el número de bloques posteriores que lo siguen.

---

## 5. Red

Los pasos que la red sigue para operar son:  

1. Las nuevas transacciones se transmiten a todos los nodos.  
2. Cada nodo recopila las transacciones en un bloque.  
3. Cada nodo trabaja en encontrar una prueba de trabajo difícil para su bloque.  
4. Cuando un nodo encuentra una prueba de trabajo, transmite el bloque a todos los nodos.  
5. Los nodos aceptan el bloque solo si todas las transacciones en él son válidas y no fueron gastadas previamente.  
6. Los nodos expresan su aceptación del bloque trabajando en la creación del siguiente bloque en la cadena, usando el hash del bloque aceptado como el hash previo.  

Los nodos siempre consideran la cadena más larga como la correcta y seguirán trabajando en extenderla.  
Si dos nodos transmiten diferentes versiones del siguiente bloque simultáneamente, algunos nodos pueden recibir uno u otro primero.  
En ese caso, trabajan en el primero que recibieron, pero guardan la otra rama en caso de que se vuelva más larga.  
El empate se rompe cuando se encuentra la siguiente prueba de trabajo y una rama se vuelve más larga; entonces los nodos que estaban trabajando en la otra rama cambian a la más larga.

---

## 6. Incentivo

Por convención, la primera transacción en un bloque especial inicia una nueva moneda propiedad del creador del bloque.  
Esto agrega un incentivo para que los nodos apoyen la red, y proporciona una forma de distribuir inicialmente monedas en circulación, ya que no hay una autoridad central para emitirlas.  
La adición constante de una cantidad de nuevas monedas es análoga a los mineros de oro que gastan recursos para agregar oro a la circulación.  

El incentivo también puede financiarse con tarifas de transacción.  
Si el valor de la salida de una transacción es menor que su valor de entrada, la diferencia es una tarifa de transacción que se agrega al valor de incentivo del bloque que contiene la transacción.  
Una vez que un número predeterminado de monedas ha ingresado en circulación, el incentivo de bloque puede pasar completamente a tarifas de transacción y estar completamente libre de inflación.

El incentivo puede ayudar a alentar a los nodos a mantenerse honestos.  
Si un atacante codicioso es capaz de reunir más CPU que todos los nodos honestos, tendría que elegir entre usarlo para engañar a la gente robándoles sus pagos, o usarlo para generar nuevas monedas.  
Debería encontrar más provechoso jugar según las reglas, tales reglas que le favorecen con más monedas nuevas que a cualquiera, que socavar el sistema y la validez de su propia riqueza.

---

## 7. Recuperación de espacio en disco

Una vez que la última transacción en una moneda está enterrada bajo suficientes bloques, las transacciones gastadas antes de ella pueden ser eliminadas para ahorrar espacio en disco.  
Para facilitar esto sin romper el hash del bloque, las transacciones se hash en un árbol de Merkle [7][2][5], con solo la raíz incluida en el hash del bloque.  
Las ramas antiguas del árbol pueden podarse.  
El hash de las transacciones más antiguas se mantiene, pero los bloques internos ya no son necesarios.  

---

## 8. Verificación de pago simplificada

Es posible verificar los pagos sin ejecutar un nodo de red completo.  
Un usuario solo necesita mantener una copia de los encabezados de los bloques de la cadena más larga de prueba de trabajo, que puede obtener consultando a los nodos de la red hasta que esté convencido de tener la cadena más larga, y obtener la rama de Merkle que vincula la transacción al bloque en el que se marca con el tiempo.  
No puede verificar la transacción por sí mismo, pero al vincularla en un lugar en la cadena, puede ver que una red de nodos la aceptó, y los bloques agregados después confirman aún más la red lo aceptó.  

Como tal, la verificación es confiable mientras los nodos honestos controlen la red, pero es más vulnerable si la red es dominada por un atacante.  
Mientras los nodos de la red puedan verificar las transacciones por sí mismos, el método simplificado puede ser engañado por transacciones falsas de un atacante, siempre y cuando el atacante pueda continuar superando a la red.  
Una estrategia de defensa sería aceptar alertas de los nodos de la red cuando detecten un bloque inválido, lo que provocaría que el software del usuario descargue el bloque completo y las transacciones alertadas para confirmar la inconsistencia.  

---

## 9. Combinación y división de valor

Aunque es posible manejar las monedas individualmente, sería engorroso hacer una transacción separada para cada centavo en una transferencia.  
Para permitir dividir y combinar valor, las transacciones contienen múltiples entradas y salidas.  
Normalmente habrá una sola entrada de una transacción previa mayor o varias entradas que se combinan, y como máximo dos salidas: una para el pago, y otra que devuelve el cambio, si lo hubiera, al remitente.  

Debe notarse que las fan-outs (cuando una transacción depende de varias transacciones, y esas a su vez dependen de otras) no son un problema aquí.  
Nunca hay la necesidad de extraer una copia completa e independiente del historial de transacciones.  

---

## 10. Privacidad

El modelo bancario tradicional logra privacidad limitando el acceso a la información a las partes involucradas y al tercero confiable.  
La necesidad de anunciar públicamente todas las transacciones excluye este método, pero la privacidad aún puede mantenerse rompiendo el flujo de información en otro lugar: manteniendo las claves públicas anónimas.  

El público puede ver que alguien está enviando una cantidad a otro alguien, pero sin información que vincule la transacción a nadie.  
Esto es similar al nivel de información visible en las bolsas de valores, donde el tiempo y tamaño de transacciones individuales, la "cinta", se hacen públicos, pero sin decir quiénes eran las partes.  

Como protección adicional, se recomienda usar una nueva clave por cada transacción para evitar que se vinculen a un propietario común.  

---

## 11. Cálculo

Supongamos que un atacante intenta generar una cadena alternativa más rápido que la cadena honesta.  
Aunque esto se logre, no introduce cambios arbitrarios, como crear valor de la nada o tomar dinero que nunca fue de él.  
Los nodos no aceptarán transacciones inválidas como pago, y los nodos honestos nunca aceptarán un bloque que los contenga.  
Un atacante solo puede intentar cambiar una de sus propias transacciones para recuperar dinero que ya gastó.  

La carrera entre la cadena honesta y la cadena de un atacante puede caracterizarse como un proceso de caminata aleatoria.  
El éxito del evento es que un bloque honesto se agregue a la cadena, aumentando su ventaja en +1, y el fracaso del evento es que el bloque del atacante se agregue, reduciendo la brecha en −1.  

La probabilidad de que un atacante alcance a partir de un déficit dado es análoga al problema de una apostador arruinado.  
Supongamos que un apostador con crédito ilimitado comienza en desventaja y juega un número potencialmente infinito de intentos para intentar ponerse a la par.  
Podemos calcular la probabilidad de que lo logre, o de que el atacante alcance la cadena honesta.  

Sea `p` la probabilidad de que un nodo honesto encuentre el siguiente bloque, y `q = 1 − p` la probabilidad del atacante.  
La probabilidad de que el atacante alcance desde un déficit de `z` bloques está dada por:

