# FUNDAMENTOS DE DESARROLLO DE SOFTWARE - TECHSOFT

En este jupyter notebook estaremos repasando algunos conceptos de gran importancia como introduccion a las capacitaciones. 
- Nombre: Luis Carlos Gutiérrez Calderón.
- Fecha: 21/04/2024

## Principios de Programación Orientada a Objetos

### ¿Que es?
La programacion orientada a objetos es un paradigma encargado de la creacion de objetos y su interaccion para resolver problemas en el software. Estos objetos representan entidades que permiten que el codigo tenga mayor flexibilidad y facilidad de mantenimiento mediante la **encapsulacion, la herencia, abstraccion y el polimorfismo** para resolver problemas de manera mas efectiva y eficiente.

### Encapsulacion
Principio que permite dar un **nivel de proteccion**(publico, privado o protegido) a tus objetos. De esta manera no puedes acceder o modificar a estos mas que atraves de algun **metodo** publico y seguro.
`
''' Generamos una clase que hace uso del encapsulamiento '''
class Carro:
  def __init__(self):
    self.__propietario = "Luis Carlos"
  
  def __modificarPropietario(self, nombre):
    self.__propietario = nombre
  
  def modificarPropietario(self, nombre):
    self.__modificarPropietario(nombre)
  
  def mostrarPropietario(self):
    print(self.__propietario);
`
`
''' Observamos que __modificarPropietario no es accesible fuera de la clase '''
carroError = Carro()

carroError.__modificarPropietario("Roberto")
carroError.mostrarPropietario()
`
`
''' Mientras que modificarPropietario no es accesible fuera de la clase '''
carroError = Carro()

carroError.modificarPropietario("Roberto")
carroError.mostrarPropietario()
`

### Abstraccion
Principio con la finalidad de ocultar detalles complejos y mostrar solo la informacion esencial al usuario, dividiendo este en partes mas pequeñas reduciendo la interaccion entre objetos a interfaces simples.

### Herencia
Principio que permite la posibilidad de crear clases dentro de otras clases. Logrando la **reutilizacion** de codigo y **comportamiento** de clases base. 
`
class Vehiculo:
    def __init__(self, marca):
        self.marca = marca

    def mover(self):
        return

class Coche(Vehiculo):
    def mover(self):
        return f"El coche {self.marca} está acelerando en la carretera."

class Bicicleta(Vehiculo):
    def mover(self):
        return f"La bicicleta {self.marca} avanza pedaleando en el camino."

''' Crear instancias de Coche y Bicicleta '''
coche = Coche("Toyota")
bicicleta = Bicicleta("Giant")

''' Utilizar los métodos heredados y sobreescritos '''
print(coche.mover())
print(bicicleta.mover())
`

### Polimorfismo
Este es la habilidad de un objeto de realizar una acción de diferentes maneras, utilizando métodos iguales que se implementen de forma diferente en varias clases.
`
class Forma:
    def area(self):
        raise NotImplementedError("Debe implementar este método en la subclase")

class Círculo(Forma):
    def area(self):
        return 3.14159 * self.radio ** 2

class Cuadrado(Forma):
    def area(self):
        return self.lado ** 2
`

### Referencias bibliograficas
- iammalf. (2022, October 29). Los 4 principios fundamentales de la programación orientada a objetos (POO). Retrieved April 22, 2024, from Diseño de Paginas Web Cusco website: https://webdesigncusco.com/los-4-principios-fundamentales-de-la-programacion-orientada-a-objetos-poo/
