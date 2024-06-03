INTRODUCCION
En un mundo cada vez más interconectado y en constante movimiento, la compra
de boletos para viajar se ha convertido en una experiencia fundamentalmente
digital. En este contexto, surge AlasLatinas, una DApp diseñada para transformar la
manera en que las personas reservan sus viajes, centrándose inicialmente en el
mercado de boletos aéreos en América Latina.
AlasLatinas no solo ofrece una plataforma de reserva de boletos convencional, sino
que también establece un entorno interactivo donde los usuarios pueden explorar
diversas opciones de vuelos, comparar precios y realizar transacciones de manera
segura y transparente, gracias a las ventajas que ofrece la tecnología blockchain.
El propósito de este informe es detallar el proceso de desarrollo de la interfaz de
usuario de AlasLatinas, resaltando los principios de ingeniería de software
aplicados, las tecnologías utilizadas y las decisiones de diseño tomadas para
satisfacer las necesidades del mercado objetivo.
Mediante la colaboración de un equipo multidisciplinario, hemos logrado crear una
experiencia de usuario intuitiva y eficiente que simplifica el proceso de reserva de
vuelos. AlasLatinas no solo busca facilitar la compra de boletos, sino también
ofrecer una plataforma que promueva la accesibilidad y la transparencia en el sector
de viajes, conectando a los usuarios con una amplia gama de opciones y destinos,
y brindando una experiencia de viaje sin complicaciones.
OBJETIVO
El objetivo de este informe es documentar exhaustivamente el proceso de desarrollo
de la interfaz de usuario de AlasLatinas, una DApp centrada en la compra de boletos
para viajar. Se destacarán los principios de ingeniería de software aplicados, las
tecnologías utilizadas y las decisiones de diseño tomadas para cumplir con los
requerimientos establecidos y satisfacer las necesidades del mercado objetivo. A
través de este documento, se busca proporcionar una visión detallada del enfoque
y los esfuerzos dedicados a crear una experiencia de usuario intuitiva, eficiente y
transparente en el ámbito de la reserva de vuelos.
Materiales que se ocuparon en este proyecto:
Computadora: El equipo de cómputo fue esencial en todas las fases del desarrollo
de la interfaz de usuario de AlasLatinas, proporcionando la potencia de
procesamiento necesaria para ejecutar todas las tareas relacionadas con el diseño,
la programación y las pruebas.
Figma: AlasLatinas confió en Figma como su herramienta principal para el diseño y
prototipado de la interfaz de usuario. Esta plataforma permitió al equipo crear
mockups detallados de las diversas pantallas de la aplicación, así como colaborar
en tiempo real. La capacidad de trabajar simultáneamente en el mismo proyecto
facilitó enormemente la comunicación y la iteración entre los miembros del equipo,
asegurando un diseño coherente y funcional.
Coolors.co: La selección de una paleta de colores adecuada es esencial para
transmitir la identidad visual de AlasLatinas. Esto facilitó la creación de una estética
visual atractiva y coherente en toda la interfaz de usuario de la plataforma.
Testnet MyNEARWallet: Para probar y experimentar con la integración de pagos en
la red NEAR Protocol, se utilizó Testnet MyNEARWallet. Esta herramienta
proporcionó un entorno seguro para simular transacciones y validar la funcionalidad
del sistema de pago de AlasLatinas. Las pruebas realizadas aquí fueron cruciales
para garantizar la fiabilidad y seguridad de las transacciones para los usuarios
finales.
Desarrollo de la proyecto.
Como primer paso vinculamos nuestra cuenta NEAR Protocol.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/f9b1fd7f-9ddb-44dd-a653-8126e0333492)
En esta sección crearemos nueva cuenta o si ya tenemos una cuenta NEAR solo
daremos iniciar sesión.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/59053cb9-534d-479b-a709-8cd6896ae031)
Si no contamos con una cuenta, daremos click a la creación de una nueva cuenta.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/7556ec77-dfb8-422a-9742-17313fd444a3)
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/11bdd3cd-4822-4212-92ce-7b2a92d39c8a)
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/4696186b-91fe-4c1b-9268-6fbfb5164b82)
Al terminar de crear nuestra cuenta nos lleva a la siguiente ventana de la interfaz
que es el menú principal de nuestro mockup.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/e3f38ec1-852e-4a2a-90a5-d5c000eefb9f)
En tas parte se mostrara las ofertas que tenemos para bridarle a los clientes.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/5259b8be-65e6-4029-9c58-01c56baf19c3)
Luego tenemos la sección de paquetes que incluye igual ofertas.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/bda54437-da0f-4773-b6c3-7b1a8c9e8361)
En la tercera opción se mostrara la reserva de vuelos para los extranjeros que solo
viajan para ver a sus familiares o amigos.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/ac455885-ed5b-436d-b20a-3dfc4d183805)
En esta sección se rellena o se selecciona en que lugar van a viajar y cuantas
personas irán incluyendo el hotel.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/49508cbf-4d51-4b89-b773-442c11d7db39)
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/111b9f06-e6e7-49d4-aadf-41d928344bfd)
Posteriormente nos lleva a la ventana de confirmación.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/0a6cbdcc-9def-4214-b1e4-c19795b90d95)
Al confirmar la transacción se mostrara esta ventana.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/d5bd6c69-4458-46af-855d-d8d4dd36c067)
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/2bce069d-9d21-49cf-bfc3-615ef8a907b8)
De ahí nos mandara a la ventana de inicio.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/3138ea19-8e24-4893-a142-8fc17be8342c)
En la siguiente ventana tenemos el blog de viajes y opiniones.
![image](https://github.com/SistemasTecTlaxiaco/AlasLatinas3.0/assets/125825307/136291fb-eecf-4c38-82cd-db8385517f9c)

RESULTADO
El resultado final es una plataforma de reserva de boletos de viaje que no solo
cumple con los estándares de usabilidad y diseño, sino que también incorpora
características innovadoras respaldadas por tecnología de vanguardia,
proporcionando una experiencia completa y satisfactoria para los usuarios de
AlasLatinas.
CONCLUSIÓN
Con la finalización de este proyecto, se ha logrado avanzar significativamente hacia
el objetivo de transformar la experiencia de reserva de boletos para viajar a través
de AlasLatinas. Utilizando herramientas clave como Figma, Coolors.co y Testnet
MyNEARWallet, hemos desarrollado una interfaz de usuario intuitiva y eficiente que
promueve la accesibilidad y la transparencia en el sector de viajes. Desde la
selección cuidadosa de la paleta de colores hasta la integración segura de pagos
en la red NEAR Protocol, cada paso del proceso de desarrollo ha sido
cuidadosamente planeado y ejecutado. El resultado final es una plataforma que no
solo cumple con los estándares de usabilidad y diseño, sino que también incorpora
características innovadoras respaldadas por tecnología de vanguardia,
proporcionando una experiencia completa y satisfactoria para los usuarios de
AlasLatinas.