
***
#   **PATRONES DE DISEÑO**
***

Definen soluciones probadas y comprobadas para varios problemas recurrentes en el desarrollo de software. No representan código real, sino formas en las que podemos organizar nuestro código para obtener resultados óptimos.

En un mundo de recursos limitados, los patrones de diseño nos ayudan a lograr la mayor cantidad de resultados con la menor cantidad de recursos utilizados. También es importante tener en cuenta que los patrones de diseño no se aplican a todas las situaciones y es crucial evaluar el problema en cuestión para elegir el mejor enfoque para ese escenario en particular.

Los patrones de diseño se dividen en algunas categorías amplias, aunque principalmente en patrones de creación, patrones estructurales y patrones de comportamiento.
## PATRONES DE CREACION 

***

Conciernen al proceso de creación de objetos
 ### 1. Singleton en Ruby
Es un patrón de diseño creacional que garantiza que tan solo exista un objeto de su tipo y proporciona un único punto de acceso a él para cualquier otro código.
Se suele utilizar en ocasiones en las que un objeto se utiliza de forma global o por lo que sea existe la restricción de no poder crear más de un objeto de una determinada clase.

El patrón tiene prácticamente los mismos pros y contras que las variables globales. Aunque son muy útiles, rompen la modularidad del código, además no se puede utilizar una clase que dependa del Singleton en otro contexto. Se tendrá que llevar también la clase Singleton. La mayoría de las veces, esta limitación aparece durante la creación de pruebas de unidad.

**Estructura**


![Estructura Singleton](https://refactoring.guru/images/patterns/diagrams/singleton/structure-es.png)

_La clase Singleton declara el método estático obtenerInstancia que devuelve la misma instancia de su propia clase._
_El constructor del Singleton debe ocultarse del código cliente. La llamada al método obtenerInstancia debe ser la única manera de obtener el objeto de Singleton._

 ### 1.1 Singleton ingenuo

Es muy fácil implementar un Singleton descuidado. Tan solo necesitas esconder el constructor e implementar un método de creación estático.

La misma clase se comporta de forma incorrecta en un entorno multihilo. Los múltiples hilos pueden llamar al método de creación de forma simultánea y obtener varias instancias de la clase Singleton.

**Ejemplo Conceptual**

_La clase Singleton define el método 'instance' que permite a los clientes tener acceso a la instancia singleton única._

`class Singleton`

  `@instance = new`

  `private_class_method :new`

_Esta implementación le permite subclase la clase Singleton mientras mantiene solo una instancia de cada subclase._

`def self.instance`

    `@instance`

  `end`

_Por último, cualquier singleton debe definir alguna lógica de negocios, que se puede ejecutar en su instancia._

 `def some_business_logic`

    #...

   `end`

`end`

_El código Cliente_

`s1 = Singleton.instance`

`s2 = Singleton.instance`

`if s1.equal?(s2)`

  `print 'Singleton works, both variables contain the same instance.'`

`else`
  
`print 'Singleton failed, variables contain different instances.'`

`end`

**Resultado de la ejecución**

`Singleton works, both variables contain the same instance.`

### 1.2 Singleton con seguridad en los hilos

Para arreglar el problema, se debe sincronizar hilos durante la primera creación del objeto Singleton.

**Ejemplo Conceptual**

_La clase Singleton define el método `intance` que permite a los clientes acceder a la instancia única de singleton._

`class Singleton`

  attr_reader :`value`

  `@instance_mutex = Mutex.new`

  private_class_method :`new`

  `def initialize`(value)

    @value = value

  `end`

_El método estático que controla el acceso a la instancia singleton._

_Esta implementación le permite subclasificar la clase Singleton mientras mantiene sólo una instancia de cada subclase alrededor._


  `def self`.instance(value)

    `return` @instance  `if`  @instance

    @instance_mutex.synchronize  `do`

      @instance ||= new(value)
    
`end`

    @instance

  `end`

_Finalmente, cualquier singleton debe definir alguna lógica de negocios, que puede ser ejecutado en su instancia._

`def some_business_logic`

    # ...

  `end`

`end`

_valor de parámetro [String]_

`def test_singleton`(value)

  singleton = `Singleton`.instance(value)

  puts singleton.value

`end`

_El código del cliente_

puts "If you see the same value, then singleton was reused (yay!)\n"\
     "If you see different values, then 2 singletons were created (booo!!)\n\n"\
     "RESULT:\n\n"

process1 = `Thread`.new { test_singleton('FOO') }
process2 = `Thread`.new { test_singleton('BAR') }
process1.join
process2.join

**Resultado de la ejecución**

