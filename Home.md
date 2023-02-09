# Welcome to the JavaScriptPro wiki!
**Este código es un ejemplo de un efecto Matrix en JavaScript que se puede dibujar en un canvas. Aquí hay una documentación para el código:<br>

1 Inicialización del canvas: Se obtiene una referencia al elemento canvas en el HTML y se obtiene un contexto de dibujo 2D.

2 Tamaño del canvas: Se determina el ancho y alto de la ventana y se establece en el canvas.

3 Arreglo de caracteres: Se define un arreglo de caracteres que se utilizarán en el efecto Matrix.

4 Variables globales: Se define un arreglo que contiene objetos Matrix, un contador para el número de objetos Matrix que se deben crear, el tamaño de la fuente, el número de columnas en el canvas y una variable frame.

5 Clase Matrix: Se define una clase Matrix que representa un objeto individual en el efecto Matrix. La clase tiene un constructor que toma las coordenadas x e y como argumentos. La clase también tiene un método draw que dibuja un carácter aleatorio en el canvas en la posición x e y y actualiza la posición y para crear la sensación de caída.

6 Función update: La función update se llama de manera recursiva a sí misma mediante la función requestAnimationFrame. La función dibuja un fondo opaco sobre el canvas y luego dibuja todos los objetos Matrix en el arreglo. Si el número de objetos Matrix es menor que el contador, se crea un nuevo objeto Matrix y se agrega al arreglo. La función también actualiza la variable frame en cada llamada.

7 Llamada a update: La función update se llama una vez al principio para iniciar el efecto Matrix.**