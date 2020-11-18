En este seccion mencionare las librerias utilizadas en el sistema

## JFlex
![Logo JFlex](https://web.cs.unlv.edu/CSC460/docs/JFlex/logo.gif)

JFlex es una herramienta para la generación de analizadores léxicos escritos en java. A partir de un fichero de especificación que describe las características lexicas de un lenguaje. JFlex genera un codigo fuente compilable que puede ser utilizado como analizador lexico. Esta libreria fue utilizada para construir nuestro analizador lexico que nos permita identificar cada uno de los tokens mediante la tabla de simbolos.

## JCup
![Logo de JCup](https://www.cs.princeton.edu/~appel/modern/java/CUP/cup_logo.gif?w=144) 

Es  un  parser-generador.    Es  un  analizador  sintáctico  que  construye  un  parser  para  gramáticas  tipo  LALR(1),  con  código  de  producción  y  asociación  de  fragmentos  de  código  JAVA.    Cuando  una  producción  en  particular  es  reconocida,  se  genera  un  archivo  fuente Java, parser.java que contiene una clase parser, con un método Symbol parser(). Esta libreria se utilizo para construir nuestro analizador sintactico y poder verificar que la sintaxis escrita en nuestro codigo es la correcta dependiendo de las reglas que hayamos anexado.

## RSyntaxTextArea
![Imagen representativa del software](https://i.ibb.co/WkYX1Bc/picture-home.png)

Esta libreria es un agregado para poder poner diferentes colores a las palabras del codigo y hacer mas agradable a la vista el editor, junto con algunas funcionalidades extra como acompletar llaves y corchetes entre otras.  