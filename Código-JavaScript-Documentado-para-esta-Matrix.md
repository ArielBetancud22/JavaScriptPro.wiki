# DOCUMENTADO EL CÓDIGO JS
**const canvas = document.getElementById("canvas")
const ctx = canvas.getContext('2d')

// Definir las variables para el ancho y alto del canvas
let cw = window.innerWidth
let ch = window.innerHeight

// Establecer el ancho y alto del canvas
canvas.width = cw
canvas.height = ch

// Definir un arreglo de caracteres para el código Matrix
let arregloNumero = [
"a", 
"b", 
"c", 
"d", 
"e", 
"f", 
"g", 
"h", 
"i", 
"j", 
"k", 
"l", 
"m", 
"n", 
"ñ", 
"o", 
"p", 
"q", 
"r", 
"s", 
"t", 
"u", 
"v", 
"w", 
"x", 
"y", 
"z",
"£",
"¥",
"§",
"¤"
];

// Definir un arreglo vacío para guardar las instancias de Matrix
let codigoArray = []

// Definir una variable para el número de caracteres en la matriz
let conteoCodigo = 200

// Definir una variable para el tamaño de la fuente
let fontSize = 15

// Definir una variable para el número de columnas
let numeroColumna = cw / fontSize

// Definir una variable para contar los cuadros
let frame = 0

// Definir una clase Matrix
class Matrix {

	// Constructor para inicializar las coordenadas x e y
	constructor(x, y) {
		this.x = x
		this.y = y
	}

	// Método para dibujar el carácter en el canvas
	draw(ctx) {

		// Seleccionar un valor al azar del arreglo y convertirlo a mayúsculas
		this.valor = arregloNumero[Math.floor(Math.random() * (arregloNumero.length - 1))].toUpperCase()

		// Definir una velocidad al azar para el carácter
		this.velocidad = Math.random() * fontSize * 3 / 4 + fontSize * 3 / 4

		// Establecer el color verde para los caracteres
		ctx.fillStyle = "rgba(0,255,0)"

		// Establecer el tamaño de la fuente y el tipo de fuente
		ctx.font = fontSize + "px san-serif"

		La siguiente línea es importante ya que establece el tamaño de fuente y la familia de fuente que se usará para escribir en el canvas. En este caso, se establece un tamaño de fuente de 15 píxeles y se utiliza la familia de fuente "san-serif".

ctx.fillStyle = "rgba(0,255,0)"
ctx.font = fontSize + "px san-serif"

También es importante documentar la siguiente línea, donde se establece el color con el que se rellenarán los caracteres escritos en el canvas. En este caso, se establece un color verde con una opacidad de 100% (rgba(0,255,0)).

ctx.fillStyle = "rgba(0,255,0)"
**