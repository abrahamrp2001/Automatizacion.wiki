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

Con esta información se procedió al diseño de una simulación usando Codesys que representa el proceso. Posterior al diseño y simulación se procedió a implementar multiplés herramientas de este software para que se hiciera m+as evidente y comprensible el comportamiento del sistema en los diferentes estados. El diseño de control y automatización se hizo por 2 caminos, uno de forma virtual usando el tiempo como variable de control asignando varoles que se encuentran en el promedio que tarda un vehículo en cada parte del proceso en el mundo real y el segundo con el uso de sensores en la versión que se implementó en un prototipo físico y funciona

![WhatsApp Image 2022-09-29 at 5 32 00 AM](https://user-images.githubusercontent.com/48248954/193012193-ec667ccd-6a20-4134-89a2-e9e0eeff7781.jpeg)

![WhatsApp Image 2022-09-29 at 5 32 11 AM](https://user-images.githubusercontent.com/48248954/193012191-8a30c99a-a3b3-4bb4-a8b6-d4281402751e.jpeg)

![WhatsApp Image 2022-09-29 at 5 32 27 AM](https://user-images.githubusercontent.com/48248954/193012185-b63ef8d6-da5b-45d4-9827-5fd12a5176a1.jpeg)

![WhatsApp Image 2022-09-29 at 5 32 38 AM](https://user-images.githubusercontent.com/48248954/193013135-314544a5-701c-45e0-a776-016f39bd3d9d.jpeg)

![WhatsApp Image 2022-09-29 at 5 42 29 AM](https://user-images.githubusercontent.com/48248954/193013164-1810bc03-bf0c-49c6-ada5-fa94c3538c7f.jpeg)
