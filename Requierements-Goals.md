Los clientes pueden reservar un box.


El jefe dispondrá de una aplicación que le muestra los diez turnos que cada box tiene al dia.
Si el usuario llega a tiempo se le asigna el box
Si el cliente se retrasa más de 20 mins se cancela la reserva y se queda disponible el estado del box.
Cada box dispone de los siguientes estados:
Libre: nadie ha reservado.
Reservada: alguien ha hecho una reserva.
Pidiendo: el mecánico está elaborando una lista de repuesto que se necesita.
En espera de respuesta: los mecánicos están esperando los repuestos necesarios.
Servidos: los mecánicos están reemplazando las piezas que han pedido.
Esperando la cuenta: los clientes están satisfechos con la reparación y han pedido la cuenta.
Pagando: los clientes ya tienen la cuenta en el box.
En preparación:  cuando los clientes se han retirado del box, y los mecánicos están preparando para que vuelva a estar libre.
Cada estado dispondrá de un tiempo prefijado.
Todas las transacciones deberán ser almacenadas .


Los mecánicos una vez el coche esté en el taller deben poder realizar un diagnóstico.
Los mecánicos dispondrán de dispositivos que les permitan secuencias los estados, pudiendo avisarles para que acudan al box cuando haya transcurrido un tiempo prefijado para cada uno de los estados.
El mecánico puede seleccionar el número del box en el que está en el dispositivo y éste guardará la hora en la que empieza a dedicarle la atención a los clientes en cada uno de los estados.

Los mecánicos deben esperar un tiempo de cortesía(parámetro del sistema de calidad en la atención de los clientes), el cual es seleccionado cuidadosamente por la dirección de la cadena de talleres.


El mecánico podrá generar una lista con las piezas de recambio necesarias para realizar la reparación.
Cada pieza está codificada a modo de un código.
El mecánico dispondrá de información sobre las compatibilidad y disponibilidad de las piezas.
El sistema debe ser capaz de generar un pedido al almacén con una lista.
El sistema debe ser capaz de realizar una previsión de las piezas disponibles(stock)
El sistema debe actualizar la base de datos del almacén con las cantidades necesarias de las piezas que se suelen usar en cada reparación.

El sistema debe actualizar el almacén de piezas disponibles (stock) cada vez que se realice una reparación.
El sistema debe ser capaz de lanzar una alarma de aprovisionamiento al almacén cuando una pieza cae por debajo de un determinado umbral de calidad.
El sistema tiene que llevar un control sobre las piezas empleadas en reparaciones.

El sistema debe ser capaz de mejorar la toma de decisiones para la previsión de las reparaciones.

El mecánico debe poder imprimir un recibo que consistirá en las piezas de recambio y la mano de obra.
Cuando el mecánico pide la cuenta se cierra el pedido del box y el estado cambia a “esperando cuenta”.

El sistema debe ser capaz de admitir pagos en efectivo o tarjeta.
Cuando se haya confirmado el pago el estado pasa a ser “en preparación”.
Una vez finalizado el pago y los mecánicos terminen de prepararlo el estado cambiará a “libre”.

El sistema debe almacenar estadísticas sobre su uso:
Tiempo medio de espera para asignar un box.
Tiempo medio de reparación de las averías.
Tiempo medio de generación de la cuenta.
Tiempo medio de preparación para que quede el box libre.
Todas las estadísticas pueden ser generadas por talleres o ciudad. 
 
