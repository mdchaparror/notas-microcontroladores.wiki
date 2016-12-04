##  TivaC LaunchPad  
Aunque generalmente prefiero trabajar directamente con el codigo C y los tolchain GCC, en esta wiki trabajare con un entorno de desarrollo basado en el Ide de Arduino llamado  [Energia](http://energia.nu/)
* Descargamos e instalamos el Ide siguiendo las instrucciones según el sistema operativo. [Descargar Energia](http://energia.nu/download/)  
* Seleccionamos la tarjeta con la que vamos a trabajar ya sea la TM4C123 o la TM4C129. 

 <img src="https://github.com/mdchaparror/notas-microcontroladores/wiki/Imagenes/SeleccionarPlacaEnergia" width="800" align="center">
* Para los usuarios en linux de 64 bits  se nos puede presentar el siguiente error `arm-none-eabi-g++: No such file or directory`
Lo solucionamos desde la consola  
`sudo dpkg --add-architecture i386`   
`sudo apt-get update`  
`sudo apt-get install libc6:i386`


