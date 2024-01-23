# PROGRAMACION REACTIVA

La programación reactiva se centra en el trabajo de flujos asíncronos, es decir datos que no están sincronizados con el flujo de datos principal de datos, se basa en el uso de observables y flujos de datos. 

Los flujos de datos son datos que se van modificando a lo largo del tiempo y que normalmente son de interés observar.

Los datos asíncronos son los que son transferidos entre dispositivos los cuales no son transmitidos con la misma velocidad entre ellos, estos datos pueden ser enviados en cualquier momento lo cual produce una ventaja ya los mismos pueden ser utilizados una vez estén disponibles en lugar de esperar a que una solicitud se complete antes de pasar a la siguiente.

![image](https://github.com/ikestrella/PrgmFR/assets/116619952/2c63fabd-395a-47fc-b7ee-4ca26f0c7c27)



## Manifiesto Reactivo
Los Sistemas Reactivos deben cumplir con siguientes principios del Reactive Manifestó:

*  **Responsivos**:  Deben responder en tiempo y de forma adecuada, gestionando los errores de manera apropiada. Responsabilidad es la base de la utilizada y usabilidad de sistemas.

* **Resilientes**:  Existen tolerancia y recuperación ante fallos. Se mantiene la responsividad incluso cuando el sistema falla.

* **Eslásticos**:  Existe la capacidad de expansión según la demanda. La responsividad se mantiene incluso con el aumento de carga de trabajo.

* **Orientados a Mensajes**:  La comunicación entre componentes se basa en el intercambio de mensajes asíncronos para evitar el acoplamiento y mejorar el aislamiento.

Deben ser altamente responsivas y capaces de adaptarse de forma dinámica a los cambios en los flujos de datos y eventos que ocurren en tiempo real.

## Patrón Observer
Un observable es una secuencia de eventos que se pueden observar a medida que ocurren, es el encargado de darnos datos.

Un observer representan los suscriptores a los eventos emitidos por los Observables, mediante los observer se puede obtener los diferentes cambios que los flujos de datos tienen en un momento en particular, es decir se observamos flujos datos y los cambios de los mismos.

## Ventajas
Los beneficios de la programacion reactiva:
* mejoras a la experiencia de usuario,  

* permite a las aplicaciones responder de manera eficiente a los eventos

* mantiene tiempos de respuesta rápidos 

* alta capacidad de adaptación (rendimiento de código).

* es mas fácil de mantener

## Desventajas



## Frameworks Reactivos

## Operadores
Los operadores son funciones de alto orden los cuales nos permiten manipular y transformar los datos que fluyen a través de los Publicadores. Los publicadores son componentes observables encargados de publicar información en el flujo de datos. 

Los operadores son esenciales para realizar operaciones como filtrado, mapeo, combinación, etc.
## Ejm Programacion Reactiva