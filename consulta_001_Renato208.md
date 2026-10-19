# Consulta 01 - Entornos de virtualización y Docker

### **Estudiante:** Renato Villavicencio


## **Pregunta 1. ¿Qué es la virtualización en informática?**
La virtualización es una tecnología que, mediante software, permite crear versiones virtuales (máquinas virtuales – VM) de recursos informáticos como sistemas operativos, servidores, redes y sistemas de almacenamiento. 
Su objetivo es aprovechar mejor los recursos físicos (hardware) de una computadora o servidor, ayudando a reducir costos y crear entornos separados para realizar pruebas o ejecutar aplicaciones (Red Hat, 2024).


## **Pregunta 2. ¿Qué es Docker y para qué sirve?**
Docker es una plataforma de software que permite crear, distribuir, administrar y ejecutar aplicaciones mediante contenedores. Su función principal es facilitar que los programas se ejecuten en diferentes entornos informáticos de forma consistente, manteniendo sus dependencias y configuraciones necesarias, lo que reduce los problemas ocasionados por las diferencias entre los entornos de desarrollo y producción (Docker, s. f.-a).


## **Pregunta 3. ¿Qué es un contenedor en Docker?**
Un contenedor en Docker es un entorno aislado en el que se ejecuta una aplicación junto con los archivos, las bibliotecas y las dependencias que necesita para funcionar.
Los contenedores son ligeros porque comparten el núcleo del sistema operativo del equipo anfitrión, en lugar de necesitar un sistema operativo completo propio, como sucede normalmente con las máquinas virtuales. Además, son portátiles, por lo que pueden ejecutarse en diferentes entornos compatibles con Docker (Docker, s. f.-b). 



## **Pregunta 4. ¿En qué situaciones se utiliza Docker?**
Se puede utilizar en:
* **Desarrollo de software:** permite crear aplicaciones en entornos controlados y evitar conflictos entre dependencias.
* **Prueba de aplicaciones:** facilita la ejecución de pruebas para detectar errores antes de publicar un programa.
* **Implementación de aplicaciones:** permite ejecutar programas en computadoras, servidores físicos o virtuales y plataformas en la nube.
* **Microservicios:** permite ejecutar por separado los componentes de una aplicación para facilitar su administración.
* **Integración y entrega continuas (CI/CD):** automatiza etapas de construcción, prueba y distribución del software.
* **Escalabilidad:** facilita aumentar o reducir la cantidad de contenedores según las necesidades de una aplicación.
* **Optimización de recursos:** permite ejecutar varias aplicaciones en un mismo servidor y aprovechar mejor su capacidad (Docker, s. f.-a).


### Referencias bibliográficas
> Docker. (s. f.-a). _What is Docker?_ Docker Docs. https://docs.docker.com/get-started/docker-overview/

> Docker. (s. f.-b). _What is a container?_ Docker Docs. https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/

> Red Hat. (2024). _Understanding virtualization_. https://www.redhat.com/en/topics/virtualization/what-is-virtualization
