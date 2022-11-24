# Creación Maquina Virtual

La creacion de la Maquina Virtual (VM) se hizo uso de la plataforma **Google Cloud**. Este  es el proceso que se llevo a cabo dentro de la plataforma para la creación de la maquina virtual:

1. **Creación de la instancia:**

En este paso lo que se tiene que hacer es seleccionar la pestaña "Instancias de VM" en esta aparece un botón llamado **"CREAR INSTANCIA"**. Tendremos que seleccionar este para crear una nueva VM.

![image](https://user-images.githubusercontent.com/100871742/203753310-113a2ab5-8170-45ce-a5e4-c1701a57e524.png)

2. **Configuración de la instancia:**

En este paso es donde tenemos que realizar todas las configuraciones que nosotros queramos para nuestra Vm, primero se solicita el nombre de la VM, la región y la zona de la VM. De la misma manera, se le pueden agregar etiquetas a la VM.

![image](https://user-images.githubusercontent.com/100871742/203754500-ef119c96-3fc0-4614-b052-a5002a2556fe.png)

Posteriormente viene la parte de la configuración de la Maquina Virtual, recordar que todas las características que modifiquemos aquí, verán afectada el costo mensual del uso de esta VM, las opciones que podemos elegir se muestran en la siguiente imagen:

![image](https://user-images.githubusercontent.com/100871742/203755814-ac4f8931-9228-460b-a8ed-f551922b8149.png)

Se puede elegir el tipo del CPU,  el tamaño de la memoria, el numero de núcleos del CPU, 
núcleos visibles y los CPU virtuales por cada núcleo.

3. **Disco de arranque:**

Aquí se especifica el sistema operativo que funcionará en la VM, tiene opciones ya preestablecidas, sin embargo se pueden modificar de acuerdo a las necesidades que requerimos, para hacer esto se hace clic en el botón **"CAMBIAR"**.

![image](https://user-images.githubusercontent.com/100871742/203839567-35c9017a-4438-43c1-a7c8-ab7212b1ff64.png)

En este caso se escogió un disco de tamaño de 10 GB con el sistema operativo Ubuntu 18.04 con la característica "Disco persistente equilibrado" debido a que estas características son suficientes para las actividades que se quieren realizar.

![image](https://user-images.githubusercontent.com/100871742/203839461-c12e96df-3bb4-4605-a343-8228122032e4.png)

Con todo lo anteriormente mencionado ya estaría configurada la VM, únicamente se hace clic en el botón **"CREAR"** para crear así la nueva instancia, de acuerdo a las caracteristicas establecidas es que se asignara una estimación mensual de la VM.

![image](https://user-images.githubusercontent.com/100871742/203839946-498205d1-93e5-49ae-b92d-bec409cd4ddc.png)

# Ejecución Maquina Virtual

Despues de haber creado la instancia de la maquina virtual esta aparecerá en una ventana con todas las instancias que ya han sido creadas. 

![image](https://user-images.githubusercontent.com/100871742/203840801-1f70efe4-079b-48a9-a62c-919bc5c70285.png)
Para ejecutarla tenemos que hacer clic en la pestaña **"SSH"**. Aparecerán varias opciones, en este caso se eligió la primera opción, ejecutando así la instancia de la VM en otra ventana del navegador.

![image](https://user-images.githubusercontent.com/100871742/203841068-aa83d4b5-7eee-4aed-a005-7ea80bce48d7.png)

![image](https://user-images.githubusercontent.com/100871742/203841295-4ac75a7c-9983-4cc5-b532-ce57c777b065.png)
