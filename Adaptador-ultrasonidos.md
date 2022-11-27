Una vez que ya sabía manejarme con FreeCAD quise intentar diseñar por mí misma una pieza. Esta pieza se usará en el proyecto de Mecatrónica. 
Teníamos un robot al que se le podían ir enganchando sensores o lo que se quisiese a unos perfiles de aluminio, además teníamos el sensor de ultrasonidos HC-SR04. 
Mi intención era que el sensor quedara totalmente cubierto, dentro de una caja. Para que nuestro robot tuviera pinta de robot y no solo de una robot técnico, pensé en que los elementos ciculares del sensor podrían hacer de ojos y ponerle una sonrisa para ser más amigable. 

## Primeros bocetos

Algo principal a la hora de diseñar algo de 0, es tener un idea en la cabeza y pasarlo a papel, poniendo medidas que se irán ajustando conforme se diseñe. Hay que llegar a un diseño que cualquiera pueda mirar y pueda reproducir en una herramienta de diseño 3D. 

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/bocetos.JPEG?raw=true)

Al final, después de los cambios que sufrió, se usarán tornillos de 10mm M3 y tuercas M3. 

## Piezas 3D
El adaptador está compuesto por 3 piezas: Agarra perfil superior, agarra perfil inferior y tapa.

### Agarra perfil superior 

El perfil de aluminio es de 12 x 12 mm, por tanto las medidas internas de esta pieza coinciden con este ancho. Esta pieza no tuvo ningún problema desde su diseño en papel, al 3D y su posterior impresión.

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/agarra_perfil_sup.png?raw=true)

### Agarra perfil inferior

Esta pieza es la que más cambios tuvo. Al principio se puede ver como la intención no era que el tornillo atravesara casi todo el largo de la pieza sino unas aletas laterales añadidas, esto se cambió para dar más robustez. El segundo cambio fue que la cajera tuviera no solo el ancho del sensor si no que cubriera todo el área para una mejor impresión. Tras la impresión pude ver que donde engancha la pieza con el perfil de alumnio quedaba bastante prieto asique le di una mayor tolerancia (2mm) para que si alguien más lo imprime no le pase. Además, también por como se imprime las tuercas laterales entraban muy justas y tuve problemas para introducirlas, le di más margen tras la impresión y las hice pasantes para no tener tantas complicaciones. 

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/agarra_perf_inf.png?raw=true)

### Tapa

En principio quería que los cilindros posteriores empujaran el sensor al final de la cajera, haciéndolos del mismo largo que los altavoces del sensor, al final decidí hacerlos mas cortos porque chocaba con otros componentes de la placa del sensor y pegarlo (a poder ser con loctite para no variar las medidas).

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/tapa1.png?raw=true) 

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/tapa2.png?raw=true)

## Ensamblado 3D

![](https://github.com/patricia241/Mecatronica-2022-2023/blob/main/Adaptador_ultrasonidos/ensamblado.png?raw=true)

## ¿Qué he aprendido?

He aprendido como es el modus operandi a la hora de querer diseñar algo. En cuanto al diseño 3D, ha sido una gran ayuda para ver equivocaciones que en el papel no ví. He usado planos de desfase para el diseño 3D de los huecos de las tuercas, para mi la herramienta principal ha sido el apartado Part Design y hacerlo todo con bocetos y restricciones. Creo que puedo mejorar bastante a la hora de diseñar pensando en que sea parametizable para poder cambiar medidas sin que dé errores y quizás hasta el extremo de tener que hacerlo de nuevo.

## Conclusiones

No es tan fácil que alguien haga un diseño y solamente tengamos que pasarlo a 3D como ponerse de 0 a diseñar, medir, mirar datasets, descargarse modelos para ver las medidas. Incluso pensar en como se va imprimir la pieza para darle más tolerancia o menos a las medidas. Este diseño después de ser impreso tuve que raspar con cuter algunas zonas ya que al imprimir las medidas no eran las que había en el diseño, por eso en el modelo 3D que he subido hay algunos cambios respecto a la pieza impresa. 
