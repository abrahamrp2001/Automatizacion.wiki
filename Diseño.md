Inicialmente para diseñar de forma acertada una solución es necesario conocer el proceso a detalle, es por esto que el primer paso fue la recolección y organización de la información con relación al acceso y sálida de vehículos de un parqueadero además de los requerimientos planteados en la solicitud de la empresa, en este apartado se identificaron y definieron:
> Entrada
> 1. Las variables del proceso:
> >* Encendido/Apagado del sistema: Dará inicio y/o final al proceso
> >* Reset: Devuleve el sistema a sus valores iniciales
> >* Sensor carro entrada: Encargado de detectar la presencia de un vehículo al llegar a la entrada del parqueadero
> >* Retirar Ticket: Permite controlar que los usuarios tomen el ticket antes de acceder al parqueadero
> >* Temporizador: Lleva los tiempos dentro del proceso
> >* Sensor carro Salida: Encargado de detectar la presencia de un vehículo al llegar a la salida del parqueadero
> >* Recibir Ticket: Permite evaluar que los usuarios hayan pagado por el servicio
> >* Contador entrada: Lleva la cuenta de cuantos vehículos ingresan diariamente al parqueadero
> >* Contador salida: Lleva la cuenta de cuantos vehículos salen diariamente del parqueadero

> 2. Los distintos estados:

> > ![image](https://user-images.githubusercontent.com/48248954/192981269-62eb14e7-105e-4724-bf2a-70596c6fbcaf.png)


> 3. Los posibles escenarios de error:

> > ![image](https://user-images.githubusercontent.com/48248954/192981452-e7f55996-7543-4f78-a81a-22662943aef8.png)

> 4. La interacción que podrían tener operarios con el sistema:
> >* Encendido del sistema
> >* Apagado del sistema
> >* Reset general del sistema

Con esta información se procedió al diseño de una simulación usando Codesys que representa el proceso. Posterior al diseño y simulación se procedió a implementar multiplés herramientas de este software para que se hiciera más evidente y comprensible el comportamiento del sistema en los diferentes estados. El diseño de control y automatización se hizo por 2 caminos, uno de forma virtual usando el tiempo como variable de control asignando varoles que se encuentran en el promedio que tarda un vehículo en cada parte del proceso en el mundo real y el segundo con el uso de sensores en la versión que se implementó en un prototipo físico y funcional

Simulación virual (tiempo)

![WhatsApp Image 2022-09-29 at 5 42 29 AM](https://user-images.githubusercontent.com/48248954/193013164-1810bc03-bf0c-49c6-ada5-fa94c3538c7f.jpeg)

Prototipo físico (sensores)

![WhatsApp Image 2022-09-29 at 6 43 44 AM](https://user-images.githubusercontent.com/48248954/193062414-7952cccc-af2e-4375-a0d5-d567c83667ed.jpeg)
