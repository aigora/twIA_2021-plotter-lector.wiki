### [DESCRIPCION]
[//]: # "Aquí haced el apartado A de moodle. Para dar formato leer:
https://github.com/aigora/punto_inicio/wiki/ANEXO:-C%C3%B3mo-dar-formato-al-texto-del-archivo-README.md.-Markdown"

Se pretende realizar un "plotter-lector", una impresora diseñada e impresa en 3D que funcione mediante diversos sensores y programas creados en Arduino, Visual Studio y Processing. El principal objetivo es que sea capaz de codificar y decodificar diferentes tipos de información, y cumpla una función distinta según el formato de los datos.
  
Para asentar las bases, se debe preparar un código que controle el lector, de manera que sea capaz de mover el papel, leer los datos y digitalizarlos. Por otro lado, debe de haber un código que controle el plotter, de manera que mueva los motores y pinte datos recibidos. 
  
El siguiente punto en el que nos debemos centrar es el resultado formado según los tipos de datos: si recibe una función matemática por ejemplo, que la impresora la dibuje. También puede recibir notas musicales(ej: do3,si1) y que el plotter-lector las toque. 
En adición, podemos decodificar el texto, recibiendo del lector datos y devolviéndolos al español. En relación, se pretende crear un conversor que sea capaz de convertir palabras a código morse y viceversa.  
  
Apartando de un lado el texto, se pretende además crear una app de dibujo mediante Processing, cuya finalidad es que la impresora dibuje el pixel art creado o se forme y guarde una imagen. 
    

Respecto al diseño, hecho en Fusion 360, está compuesto por un eje horizontal, un rodillo que mueve el papel y otro que sube y baja el boli:  
  
![](https://github.com/aigora/twIA_2021-plotter-lector/blob/master/Im%C3%A1genes/Tarea31-3-21/Plotter-Lector%20Dise%C3%B1o3D.jpg)
***  
Diagrama para el plotter:  
![](https://github.com/aigora/twIA_2021-plotter-lector/blob/master/Im%C3%A1genes/Tarea31-3-21/FlowTotal.png) 
***
Diagrama para el lector:  
![](https://github.com/aigora/twIA_2021-plotter-lector/blob/master/Im%C3%A1genes/Tarea31-3-21/FlowTotal-Page-2.png) 
***
***


