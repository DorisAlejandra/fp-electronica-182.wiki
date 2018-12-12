
**Métodos en lenguaje de programación Python.**
***

Los métodos de una clase, por defecto, funcionan de la siguiente forma:

**Caso 1: Métodos de Instancia**

Una clase sin classmethod o staticmethod. Como mencionas, self o cls no son palabras reservadas pero son las sugeridas para mantener un estándar en la Programación Orientada a Objetos en Python:

     class Clase:
         def __init__(cualquiercosa, nombre):
             cualquiercosa.nombre = nombre
         def hola(cualquiercosa):
             print('¡Hola, %s!' % cualquiercosa.nombre)
Efectivamente, todos los métodos de una clase necesitan tener la referencia a la instancia. Como puedes apreciar ni siquiera estoy usando self.

![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/1.PNG)
      

Esto es equivalente, aunque un poco tonto, pero demuestra la forma en que un método es llamada usando una instancia de la clase:

![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/2.PNG)

No es posible llamar el método sin una instancia de por medio a menos que uses classmethod como veremos en el **Caso 2:**

     >>> Clase.hola()
     Traceback (most recent call last):
     File "clases.py", line 11, in <module>
     Clase.hola()
     TypeError: unbound method hola() must be called with Clase instance as first argument (got nothing instead)

***

**Caso 2: Métodos de Clase**
Una clase con classmethod. Al decorar un método con classmethod lo que le estás diciendo a Python es: "Python, por si acaso quiero usar ese método sin tener una instancia así que no me vengas con tonterías de self". Y Python te responderá: "Ok, pero entonces dame una referencia a la clase". Nuevamente, no es necesario usar cls:

![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/3.PNG)

Esta clase ni siquiera tiene constructor, es una clase sin sentido que solo te saluda pero la puedes llamar sin necesidad de tener una instancia de la clase. Podrías hacer algo como esto:

![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/4.PNG)

El método desde_nombre lo que hace realmente es retornar una instancia de la clase. En este caso no hay mucha ciencia pero es muy útil en casos complejos en los que los datos recibidos no concuerdan con los parámetros del constructor.
![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/5.PNG)

***

**Caso 3: Métodos Estáticos**

Clase con staticmethod. En resumen lo que le dices a Python es "Python, voy a crear un método sin instancia y sin clase asi que no me vengas con tonterías de self o cls". Y Python te responderá: "¿Sabes que eso lo puedes hacer sin necesidad de una clase, no?". Un método con @staticmethod es prácticamente una forma elegante de llamar una función desde una clase, ya que no recibe ni la instancia, ni la clase misma.

Personalmente lo he usado pocas veces pero se me vienen casos en los que este método podría estar estrechamente relacionada a los datos que manejas en la clase y quieres mantener todo en el mismo sitio. Es decir, en vez de crear una función "helper" en otro módulo, pues lo creas en la misma clase como algún tipo de validación:

![](https://github.com/DorisAlejandra/fp-electronica-182/blob/master/6.PNG)

***
**MÉTODOS ESPECIALES**

   * _ __init__ _(self, args)

Método llamado después de crear el objeto para realizar tareas de inicialización.

  *  _ __new__ _(cls, args)

Método exclusivo de las clases de nuevo estilo que se ejecuta antes que __init__ y que se encarga de construir y devolver el objeto en sí. Es equivalente a los constructores de C++ o Java. Se trata de un método estático, es decir, que existe con independencia de las instancias de la clase: es un método de clase, no de objeto, y por lo tanto el primer parámetro no es self, sino la propia clase: cls.

   *  _ __del__ _(self)

Método llamado cuando el objeto va a ser borrado. También llamado destructor, se utiliza para realizar tareas de limpieza.

  * _ __str__ _(self)

Método llamado para crear una cadena de texto que represente a nuestro objeto. Se utiliza cuando usamos print para mostrar nuestro objeto o cuando usamos la función str(obj) para crear una cadena a partir de nuestro objeto.

   * _ __cmp__ _(self, otro)

Método llamado cuando se utilizan los operadores de comparación para comprobar si nuestro objeto es menor, mayor o igual al objeto pasado como parámetro. Debe devolver un número negativo si nuestro objeto es menor, cero si son iguales, y un número positivo si nuestro objeto es mayor. Si este método no está definido y se intenta comparar el objeto mediante los operadores <, <=, > o >= se lanzará una excepción. Si se utilizan los operadores == o != para comprobar si dos objetos son iguales, se comprueba si son el mismo objeto (si tienen el
mismo id).

   * _ __len__ _(self)

Método llamado para comprobar la longitud del objeto. Se utiliza, Por ejemplo, cuando se llama a la función len(obj) sobre nuestro objeto.
Como es de suponer, el método debe devolver la longitud del objeto.

**Métodos principales del objeto String**

En Python, todo es un objeto y por tanto, cualquier variable cuyo valor sea de tipo string, podrá ser tratada como un subtipo del objeto string, el cuál dispone de métodos que son heredados por dicho subtipo.

**Métodos de formato**

**Convertir a mayúscula la primera letra**

Método: capitalize()

Retorna: una copia de la cadena con la primera letra en mayúsculas.

     >>> cadena = "bienvenido a mi aplicación" 
     >>> print cadena.capitalize()
     Bienvenido a mi aplicación

**Convertir una cadena a minúsculas**

Método: lower()

Retorna: una copia de la cadena en minúsculas.

    >>> cadena = "Hola Mundo" 
    >>> print cadena.lower()
    hola mundo

**Convertir una cadena a mayúsculas**

Método: upper()

Retorna: una copia de la cadena en mayúsculas.

    >>> cadena = "Hola Mundo" 
    >>> print cadena.upper()
    HOLA MUNDO
  

**Convertir mayúsculas a minúsculas y viceversa**

Método: swapcase()

Retorna: una copia de la cadena convertidas las mayúsculas en minúsculas y viceversa.
 
    >>> cadena = "Hola Mundo" 
    >>> print cadena.swapcase()
    holA mUNDO

**Convertir una cadena en Formato Título**

Método: title()

Retorna: una copia de la cadena convertida.

     >>> cadena = "hola mundo" 
     >>> print cadena.title()
     Hola Mundo

**Centrar un texto**

Método: center(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena centrada.

    >>> cadena = "bienvenido a mi aplicación".capitalize() 
    >>> print cadena.ljust(50, "=")

   ===========Bienvenido a mi aplicación============ 

    >>> print cadena.center(50, " ") 
           Bienvenido a mi aplicación

**Alinear texto a la izquierda**

Método: ljust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la izquierda.

    >>> cadena = "bienvenido a mi aplicación".capitalize() 
    >>> print cadena.ljust(50, "=")
    Bienvenido a mi aplicación=======================

**Alinear texto a la derecha**

Método: rjust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la derecha.


    >>> cadena = "bienvenido a mi aplicación".capitalize() 
    >>> print cadena.ljust(50, "=")
     =======================Bienvenido a mi aplicación
 
    >>> print cadena.rjust(50, " ") 
                       Bienvenido a mi aplicación

**Rellenar un texto anteponiendo ceros**

Método: zfill(longitud)

Retorna: una copia de la cadena rellena con ceros a la izquierda hasta alcanzar la longitud final indicada.

     >>> numero_factura = 1575 
     >>> print str(numero_factura).zfill(12) 
     000000001575

***
**MÉTODOS DE BUSQUEDA**

**Contar cantidad de apariciones de una subcadena**

Método: count("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la cantidad de apariciones de subcadena dentro de cadena.
    
     >>> cadena = "bienvenido a mi aplicación".capitalize()
     >>> print cadena.count("a")
     3

**Buscar una subcadena dentro de una cadena**

Método: find("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la posición donde inicia la subcadena dentro de cadena. Si no la encuentra, retorna -1.

     >>> cadena = "bienvenido a mi aplicación".capitalize()
     >>> print cadena.find("mi")
     13
     >>> print cadena.find("mi",0,10)
     -1

***
**MÉTODOS DE VALIDACIÓN.**

**Saber si una cadena comienza con una subcadena determinada**

Método: startswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False

     >>> cadena = "bienvenido a mi aplicación".capitalize()
     >>> print cadena.startswith("Bienvenido")
     True
     >>> print cadena.startswith("aplicación") 
     False
     >>> print cadena.startswith("aplicación", 16) 
     True

**Saber si una cadena finaliza con una subcadena determinada.**

Método: endswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False

     >>> cadena = "bienvenido a mi aplicación".capitalize()
     >>> print cadena.endswith("aplicación") 
     True
     >>> print cadena.endswith("Bienvenido")
     False
     >>> print cadena.endswith("Bienvenido", 0, 10) 
     True

**Saber si una cadena es alfanumérica**
Método: isalnum()

Retorna: True o False

     >>> cadena = "pepegrillo 75"
     >>> print cadena.isalnum() 
     False
     >>> cadena = "pepegrillo"
     >>> print cadena.isalnum() 
     True
     >>> cadena = "pepegrillo"
     >>> print cadena.isalnum() 
     True

**Saber si una cadena es alfabética>**

Método: isalpha()

Retorna: True o False
  
     >>> cadena = "pepegrillo 75"
     >>> print cadena.isalpha() 
     False
     >>> cadena = "pepegrillo"
     >>> print cadena.isalpha() 
     True
     >>> cadena = "pepegrillo"
     >>> print cadena.isalpha() 
     False

**Saber si una cadena es numérica.**
Método: isdigit()

Retorna: True o False

     >>> cadena = "pepegrillo 75" 
     >>> print cadena.isdigit() 
     False 
     >>> cadena = "7584" 
     >>> print cadena.isdigit() 
     True 
     >>> cadena = "75 84" 
     >>> print cadena.isdigit() 
     False
     >>> cadena = "75.84" 
     >>> print cadena.isdigit() 
     False

**Saber si una cadena contiene solo minúsculas.**

Método: islower()

Retorna: True o False

    >>> cadena = "pepe grillo" 
    >>> print cadena.islower() 
    True 
    >>> cadena = "Pepe Grillo" 
    >>> print cadena.islower() 
    False 
    >>> cadena = "Pepegrillo" 
    >>> print cadena.islower() 
    False
    >>> cadena = "pepegrillo75" 
    >>> print cadena.islower()
    True

**Saber si una cadena contiene solo mayúsculas.**

Método: isupper()

Retorna: True o False

    >>> cadena = "PEPE GRILLO" 
    >>> print cadena.isupper() 
    True 
    >>> cadena = "Pepe Grillo" 
    >>> print cadena.isupper() 
    False 
    >>> cadena = "Pepegrillo" 
    >>> print cadena.isupper() 
    False
    >>> cadena = "PEPEGRILLO" 
    >>> print cadena.isupper() 
    True
**Saber si una cadena contiene solo espacios en blanco.**

Método: isspace()

Retorna: True o False

    >>> cadena = "pepe grillo" 
    >>> print cadena.isspace() 
    False 
    >>> cadena = " " 
    >>> print cadena.isspace() 
    True

**Saber si una cadena tiene Formato De Título.**

Método: istitle()

Retorna: True o False

    >>> cadena = "Pepe Grillo" 
    >>> print cadena.istitle() 
    True 
    >>> cadena = "Pepe grillo" 
    >>> print cadena.istitle() 
    False
***
**MÉTODOS DE SUSTITUCIÓN**

**Dar formato a una cadena, sustituyendo texto dinámicamente.**

Método: format(*args, **kwargs)

Retorna: la cadena formateada.

    >>> cadena = "bienvenido a mi aplicación {0}" 
    >>> print cadena.format("en Python") 
    bienvenido a mi aplicación en Python 
 
    >>> cadena = "Importe bruto: ${0} + IVA: ${1} = Importe neto: {2}" 
    >>> print cadena.format(100, 21, 121) 
    Importe bruto: $100 + IVA: $21 = Importe neto: 121 
 
    >>> cadena = "Importe bruto: ${bruto} + IVA: ${iva} = Importe neto: {neto}" 
    >>> print cadena.format(bruto=100, iva=21, neto=121) 
    Importe bruto: $100 + IVA: $21 = Importe neto: 121 
 
    >>> print cadena.format(bruto=100, iva=100 * 21 / 100, neto=100 * 21 / 100 + 100)
    Importe bruto: $100 + IVA: $21 = Importe neto: 121
**Reemplazar texto en una cadena**

Método: replace("subcadena a buscar", "subcadena por la cual reemplazar")

Retorna: la cadena reemplazada.

    >>> buscar = "nombre apellido" 
    >>> reemplazar_por = "Juan Pérez" 
    >>> print "Estimado Sr. nombre apellido:".replace(buscar, reemplazar_por) 
    Estimado Sr. Juan Pérez:
**Eliminar caracteres a la izquierda y derecha de una cadena**

Método: strip(["caracter"])

Retorna: la cadena sustituida.

    >>> cadena = "   www.eugeniabahit.com   " 
    >>> print cadena.strip()
    www.eugeniabahit.com
 
    >>> print cadena.strip(' ')
    www.eugeniabahit.com

**Eliminar caracteres a la izquierda de una cadena**

Método: lstrip(["caracter"])

Retorna: la cadena sustituida.

     >>> cadena = "www.eugeniabahit.com" 
     >>> print cadena.lstrip("w." )
     eugeniabahit.com
 
     >>> cadena = "       www.eugeniabahit.com" 
     >>> print cadena.lstrip()
     www.eugeniabahit.com

**Eliminar caracteres a la derecha de una cadena**

Método: rstrip(["caracter"])

Retorna: la cadena sustituida.

    >>> cadena = "www.eugeniabahit.com       " 
    >>> print cadena.rstrip( )
    www.eugeniabahit.com

***
**MÉTODOS DE UNIÓN Y DIVISIÓN.**
**Unir una cadena de forma iterativa.**

Método: join(iterable)

Retorna: la cadena unida con el iterable (la cadena es separada por cada uno de los elementos del iterable).

    >>> formato_numero_factura = ("Nº 0000-0", "-0000 (ID: ", ")") 
    >>> numero = "275" 
    >>> numero_factura = numero.join(formato_numero_factura) 
    >>> print numero_factura 
    Nº 0000-0275-0000 (ID: 275)
**Partir una cadena en tres partes, utilizando un separador**

Método: partition("separador")

Retorna: una tupla de tres elementos donde el primero es el contenido de la cadena previo al separador, el segundo, el separador mismo y el tercero, el contenido de la cadena posterior al separador.

    >>> tupla = "http://www.eugeniabahit.com".partition("www.") 
    >>> print tupla 
    ('http://', 'www.', 'eugeniabahit.com') 
 
    >>> protocolo, separador, dominio = tupla 
    >>>> print "Protocolo: {0}\nDominio: {1}".format(protocolo, dominio) 
    Protocolo: http:// 
    Dominio: eugeniabahit.com

**Partir una cadena en varias partes, utilizando un separador.**

Método: split("separador")

Retorna: una lista con todos elementos encontrados al dividir la cadena por un separador.

    >>> keywords = "python, guia, curso, tutorial".split(", ") 
    >>> print keywords 
    ['python', 'guia', 'curso', 'tutorial']
**Partir una cadena en en líneas**

Método: splitlines()

Retorna: una lista donde cada elemento es una fracción de la cadena divida en líneas.

    >>> texto = """Linea 1
    Linea 2
    Linea 3
    Linea 4
    """ 
    >>> print texto.splitlines() 
    ['Linea 1', 'Linea 2', 'Linea 3', 'Linea 4'] 
    >>> texto = "Linea 1\nLinea 2\nLinea 3" 
    >>> print texto.splitlines() 
    ['Linea 1', 'Linea 2', 'Linea 3']
***
**BIBLIOGRAFIA**

https://es.stackoverflow.com/questions/936/c%C3%B3mo-son-los-m%C3%A9todos-de-una-clase-python-por-defecto?fbclid=IwAR2at00QCpC-qQEZ_rxYVKs5zfAjjbxJuVhRYNUiechmn6hp08e89Ob0R94.

https://launchpadlibrarian.net/18980633/Python%20para%20todos.pdf

https://librosweb.es/libro/python/capitulo-6/metodos-de-union-y-division.html
