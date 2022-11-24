En esta actividad se llevará a cabo la comparación entre los tiempo de ejecución de 4 diferentes programas que usan paralelización, estos códigos se realizarán en un a Raspberry pi4 de 8GB y en una maquina virtual con una arquitectura de 64 bits, 12 GB de RAM y usa Ubuntu como sistema operativo.
***
## Actividad 1.1 
Esta actividad consiste en calcular el valor de Pi usando 1*10^9 pasos usando el siguiente numero de Threads: 4, 15, 20, 35, 50, 100 y 150, para esto se realizo un código por cada valor de Threads diferente.

### Tiempos Maquina Virtual:
* 4 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747268-556a3483-3e09-489c-a5ad-fa51393cab22.png)
* 15 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747479-77f19096-b29b-42ad-bea5-ce018d078ca5.png)
* 20 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747596-6a780efd-db8b-47b5-ba5c-101cd2bceb0b.png)
* 35 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747729-00f68ea6-13f0-4ed6-b79a-8998b9263459.png)
* 50 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747834-9d9407cf-b5ed-40b6-88c8-40129aa50f85.png)
* 100 Threads:

![image](https://user-images.githubusercontent.com/100871742/203747952-314fd597-f20e-461f-983d-05bb9013e29c.png)
* 150 Threads:

![image](https://user-images.githubusercontent.com/100871742/203748103-e6717baa-7760-4b66-a4e0-cbe97c9b9846.png)

### Tiempos Raspberry:
* 4 Threads:

![image](https://user-images.githubusercontent.com/100871742/203741091-751f41f2-66a0-474a-9c76-23df751ef417.png)
* 15 Threads:

![image](https://user-images.githubusercontent.com/100871742/203741619-1695f598-e483-4275-b07c-a55bf95e6692.png)
* 20 Threads:

![image](https://user-images.githubusercontent.com/100871742/203741873-528a4d50-ed33-4c79-838e-4bbdbbaa0da3.png)
* 35 Threads:

![image](https://user-images.githubusercontent.com/100871742/203742219-d7890c53-569d-4b0c-9980-e946ac0fcad2.png)
* 50 Threads:

![image](https://user-images.githubusercontent.com/100871742/203742856-fd547907-a87b-4aa6-befb-d40461f8105b.png)
* 100 Threads:

![image](https://user-images.githubusercontent.com/100871742/203740388-e8775be7-e3eb-45db-9de9-bab443b1425d.png)
* 150 Threads:

![image](https://user-images.githubusercontent.com/100871742/203743087-6ad03942-1404-4307-bae5-18c21e0ae69e.png)
***
## Actividad 1.2
Esta actividad consiste en códigos que mediante paralelización puedan resolver ecuaciones diferenciales, utilizando secciones de paralelización, en cada una de estas se utilizan diferente numero de iteraciones para conocer el numero de puntos más eficiente para resolver la ecuación.

### Tiempo Maquina Virtual:

![image](https://user-images.githubusercontent.com/100871742/203750445-84b55e17-89e0-4a6f-ac66-02c060f065f9.png)
### Tiempo Raspberry:

![image](https://user-images.githubusercontent.com/100871742/203743544-7a690cc2-5de5-4f52-b19b-430f3d6422ec.png)

***
## Actividad 2.1
Esta actividad consiste en desarrollar un programa en C usando OpenMP que realice el efecto espejo con 20 diferentes imágenes de más de 2000 pixeles por lado.

### Tiempo Maquina Virtual:

![image](https://user-images.githubusercontent.com/100871742/203751433-d77bb03f-cda4-4ad5-a52d-b0f101c7e4b8.png)
### Tiempo Raspberry:

![image](https://user-images.githubusercontent.com/100871742/203744448-260b24ec-2325-4d6e-b30a-a12ed3f512d6.png)

***
## Actividad 2.2
Esta actividad consiste en realizar el efecto de desenfoque usando paralelización a una imagen 20 veces, con diferentes niveles de desenfoque, cada imagen tiene un nivel diferente.

### Tiempo Maquina Virtual:

![image](https://user-images.githubusercontent.com/100871742/203755034-99c3335c-834d-4760-9d79-862d44dd25c1.png)
### Tiempo Raspberry:

![image](https://user-images.githubusercontent.com/100871742/203752107-9d45d2a1-8eeb-49ee-a305-fda46958241e.png)

***