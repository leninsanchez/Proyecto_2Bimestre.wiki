
***
#   **PATRONES DE DISEÑO**
***

Definen soluciones probadas y comprobadas para varios problemas recurrentes en el desarrollo de software. No representan código real, sino formas en las que podemos organizar nuestro código para obtener resultados óptimos.

En un mundo de recursos limitados, los patrones de diseño nos ayudan a lograr la mayor cantidad de resultados con la menor cantidad de recursos utilizados. También es importante tener en cuenta que los patrones de diseño no se aplican a todas las situaciones y es crucial evaluar el problema en cuestión para elegir el mejor enfoque para ese escenario en particular.

Los patrones de diseño se dividen en algunas categorías amplias, aunque principalmente en patrones de creación, patrones estructurales y patrones de comportamiento.
# 1. PATRONES DE CREACION 

***

Conciernen al proceso de creación de objetos
 ## 1.1 Singleton 
Es un patrón de diseño creacional que garantiza que tan solo exista un objeto de su tipo y proporciona un único punto de acceso a él para cualquier otro código.
Se suele utilizar en ocasiones en las que un objeto se utiliza de forma global o por lo que sea existe la restricción de no poder crear más de un objeto de una determinada clase.

El patrón tiene prácticamente los mismos pros y contras que las variables globales. Aunque son muy útiles, rompen la modularidad del código, además no se puede utilizar una clase que dependa del Singleton en otro contexto. Se tendrá que llevar también la clase Singleton. La mayoría de las veces, esta limitación aparece durante la creación de pruebas de unidad.

**ESTRUCTURA**

![Estructura Singleton](https://refactoring.guru/images/patterns/diagrams/singleton/structure-es.png)

_La clase Singleton declara el método estático obtenerInstancia que devuelve la misma instancia de su propia clase._
_El constructor del Singleton debe ocultarse del código cliente. La llamada al método obtenerInstancia debe ser la única manera de obtener el objeto de Singleton._

**BENEFICIOS** 

*  Tener la certeza de que una clase tiene una única instancia
*  Obtener un punto de acceso global a dicha instancia.
* El objeto Singleton solo se inicializa cuando se requiere por primera vez.

**APLICABILIDAD**

Se utiliza el patrón Singleton cuando una clase de nuestro programa tan solo deba tener una instancia disponible para todos los clientes; por ejemplo, un único objeto de base de datos compartido por distintas partes del programa.

El patrón Singleton deshabilita el resto de las maneras de crear objetos de una clase, excepto el método especial de creación. Este método crea un nuevo objeto, o bien devuelve uno existente si ya ha sido creado.

 Utiliza el patrón Singleton cuando necesitemos un control más estricto de las variables globales.

Al contrario que las variables globales, el patrón Singleton garantiza que haya una única instancia de una clase. A excepción de la propia clase Singleton, nada puede sustituir la instancia en caché.

Debemos tener en cuenta que siempre se podrá ajustar esta limitación y permitir la creación de cierto número de instancias Singleton. La única parte del código que requiere cambios es el cuerpo del método getInstance.

**RELACIONES CON OTROS PATRONES**

Una clase fachada a menudo puede transformarse en una Singleton, ya que un único objeto fachada es suficiente en la mayoría de los casos.

Flyweight podría asemejarse a Singleton si de algún modo pudieras reducir todos los estados compartidos de los objetos a un único objeto flyweight. Pero existen dos diferencias fundamentales entre estos patrones:

- Solo debe haber una instancia Singleton, mientras que una clase Flyweight puede tener varias instancias con distintos estados intrínsecos.
- El objeto Singleton puede ser mutable. Los objetos flyweight son inmutables.

Los patrones Abstract Factory, Builder y Prototype pueden todos ellos implementarse como Singletons.

 ## 1.1.1 Singleton ingenuo

Es muy fácil implementar un Singleton descuidado. Tan solo necesitas esconder el constructor e implementar un método de creación estático.

La misma clase se comporta de forma incorrecta en un entorno multihilo. Los múltiples hilos pueden llamar al método de creación de forma simultánea y obtener varias instancias de la clase Singleton.

**EJEMPLO CONCEPTUAL EN RUBY**

> _La clase Singleton define el método 'instance' que permite a los clientes tener acceso a la instancia singleton única._

```
class Singleton

  @instance = new

  private_class_method :new

```
> _Esta implementación le permite subclase la clase Singleton mientras mantiene solo una instancia de cada subclase._

```
def self.instance
    @instance

  end
```
> _Por último, cualquier singleton debe definir alguna lógica de negocios, que se puede ejecutar en su instancia._
```
  def some_business_logic
    # ...
  end
end

```
> _El código Cliente_

```
s1 = Singleton.instance
s2 = Singleton.instance

if s1.equal?(s2)
  print 'Singleton works, both variables contain the same instance.'
else
  print 'Singleton failed, variables contain different instances.'
end

```

> **Resultado de la ejecución**

```
Singleton works, both variables contain the same instance.
```


## 1.1.2 Singleton con seguridad en los hilos

Para arreglar el problema, se debe sincronizar hilos durante la primera creación del objeto Singleton.

**EJEMPLO CONCEPTUAL**

> _La clase Singleton define el método `intance` que permite a los clientes acceder a la instancia única de singleton._

```
class Singleton
  attr_reader :value

  @instance_mutex = Mutex.new

  private_class_method :new

  def initialize(value)
    @value = value
  end

```

> _El método estático que controla el acceso a la instancia singleton._

> _Esta implementación le permite subclasificar la clase Singleton mientras mantiene sólo una instancia de cada subclase alrededor._

```
 def self.instance(value)
    return @instance if @instance

    @instance_mutex.synchronize do
      @instance ||= new(value)
    end

    @instance
  end

```

> _Finalmente, cualquier singleton debe definir alguna lógica de negocios, que puede ser ejecutado en su instancia._

```

 def some_business_logic
    # ...
  end
end

```

> _valor de parámetro [String]_

```
def test_singleton(value)
  singleton = Singleton.instance(value)
  puts singleton.value
end

```

> _El código del cliente_

```

Puts "If you see the same value, then singleton was reused (yay!)\n"\
     "If you see different values, then 2 singletons were created (booo!!)\n\n"\
     "RESULT:\n\n"

process1 = Thread.new { test_singleton('FOO') }
process2 = Thread.new { test_singleton('BAR') }
process1.join
process2.join

```

> **Resultado de la ejecución**
```

If you see the same value, then singleton was reused (yay!)

If you see different values, then 2 singletons were created (booo!!)

RESULT:

FOO
FOO

```

## 1.2. Método de fábrica

Permite que una interfaz o una clase cree un objeto, pero permite que las subclases decidan qué clase u objeto instanciar. Usando el método Factory, tenemos las mejores formas de crear un objeto. Aquí, los objetos se crean sin exponer la lógica al cliente y para crear el nuevo tipo de objeto, el cliente utiliza la misma interfaz común.

**ESTRUCTURA**

![Estructura de  fabrica](https://refactoring.guru/images/patterns/diagrams/factory-method/structure.png)

1. El **Producto** declara la interfaz, que es común a todos los objetos que puede producir la clase creadora y sus subclases.
2. Los **Productos Concretos** son distintas implementaciones de la interfaz de producto.
3. La clase **Creadora** declara el método fábrica que devuelve nuevos objetos de producto. Es importante que el tipo de retorno de este método coincida con la interfaz de producto. Se puede declarar el patrón Factory Method como abstracto para forzar a todas las subclases a implementar sus propias versiones del método. Como alternativa, el método fábrica base puede devolver algún tipo de producto por defecto.

_Observamos que, a pesar de su nombre, la creación de producto no es la principal responsabilidad de la clase creadora. Normalmente, esta clase cuenta con alguna lógica de negocios central relacionada con los productos. El patrón Factory Method ayuda a desacoplar esta lógica de las clases concretas de producto. Aquí tenemos una analogía: una gran empresa de desarrollo de software puede contar con un departamento de formación de programadores. Sin embargo, la principal función de la empresa sigue siendo escribir código, no preparar programadores._

4. Los **Creadores Concretos** sobrescriben el Factory Method base, de modo que devuelva un tipo diferente de producto.

Observamos que el método fábrica no tiene que **crear** nuevas instancias todo el tiempo. También se puede devolver objetos existentes de una memoria caché, una agrupación de objetos, u otra fuente.

**VENTAJAS DE UTILIZAR EL MÉTODO FÁBRICA:**

- Podemos agregar fácilmente los nuevos tipos de productos sin alterar el código de cliente existente.
- Generalmente, se evita el acoplamiento estrecho entre los productos y las clases y objetos del creador.
- El patrón de diseño del Método de Fábrica también ayuda a mantener el Principio de Responsabilidad Única donde las clases y objetos que manejan una funcionalidad específica dan como resultado un mejor código.

**DESVENTAJAS DE UTILIZAR EL MÉTODO FÁBRICA:**

- Para crear un objeto de producto concreto en particular, el cliente puede tener que subclasificar la clase de creador.
- Termina con una gran cantidad de archivos pequeños, es decir, desorden de archivos.

**APLICABILIDAD**

 Utiliza el Método Fábrica cuando no conozcas de antemano las dependencias y los tipos exactos de los objetos con los que deba funcionar tu código.
El patrón Factory Method separa el código de construcción de producto del código que hace uso del producto. Por ello, es más fácil extender el código de construcción de producto de forma independiente al resto del código.

 Utiliza el Factory Method cuando quieras ofrecer a los usuarios de tu biblioteca o framework, una forma de extender sus componentes internos.
La herencia es probablemente la forma más sencilla de extender el comportamiento por defecto de una biblioteca o un framework. Pero, ¿cómo reconoce el framework si debe utilizar nuestra subclase en lugar de un componente estándar?
La solución es reducir el código que construye componentes en todo el framework a un único patrón Factory Method y permitir que cualquiera sobrescriba este método además de extender el propio componente.

 Utiliza el Factory Method cuando quieras ahorrar recursos del sistema mediante la reutilización de objetos existentes en lugar de reconstruirlos cada vez.
A menudo experimentas esta necesidad cuando trabajas con objetos grandes y que consumen muchos recursos, como conexiones de bases de datos, sistemas de archivos y recursos de red.

**EJEMPLO DEL MÉTODO FÁBRICA EN PHYTON**

> _Código Python para el método de fábrica_

```
class FrenchLocalizer:

```

> _simplemente devuelve la versión_ 

```
 def __init__(self): 
  
        self.translations = {"car": "voiture", "bike": "bicyclette", 
                             "cycle":"cyclette"} 
  
    def localize(self, message): 

```

> _cambiar el mensaje usando traducciones_

```
return self.translations.get(msg, msg) 
  
class SpanishLocalizer: 

```

> _simplemente devuelve la versión en español_

```

    def __init__(self): 
        self.translations = {"car": "coche", "bike": "bicicleta", 
                             "cycle":"ciclo"} 
  
    def localize(self, msg): 

```

> _cambiar el mensaje usando traducciones_

```
  return self.translations.get(msg, msg) 
  
class EnglishLocalizer: 

```

> _Simplemente devuelva el mismo mensaje_

```

    def localize(self, msg): 
        return msg 
  
def Factory(language ="English"): 

```

_Método de fábrica_


```

 localizers = {
 
        "French": FrenchLocalizer, 
        "English": EnglishLocalizer, 
        "Spanish": SpanishLocalizer, 
    } 

return localizers[language]() 
  
if __name__ == "__main__": 
  
    f = Factory("French") 
    e = Factory("English") 
    s = Factory("Spanish") 
  
    message = ["car", "bike", "cycle"] 
  
    for msg in message:
 
        print(f.localize(msg)) 

        print(e.localize(msg)) 

        print(s.localize(msg)) 

```

## 1.3. Builder

Es un patrón de diseño creacional que nos permite construir objetos complejos paso a paso. El patrón nos permite producir distintos tipos y representaciones de un objeto empleando el mismo código de construcción.

**APLICABILIDAD**

Utiliza el patrón Builder para evitar un “constructor telescópico”.
Digamos que tenemos un constructor con diez parámetros opcionales. Invocar a semejante bestia es poco práctico, por lo que sobrecargamos el constructor y creamos varias versiones más cortas con menos parámetros. Estos constructores siguen recurriendo al principal, pasando algunos valores por defecto a cualquier parámetro omitido.
El patrón Builder permite construir objetos paso a paso, utilizando tan solo aquellos pasos que realmente necesitamos. Una vez implementado el patrón, ya no hará falta apiñar decenas de parámetros dentro de los constructores.

Utiliza el patrón Builder cuando quieras que el código sea capaz de crear distintas representaciones de ciertos productos (por ejemplo, casas de piedra y madera).
El patrón Builder se puede aplicar cuando la construcción de varias representaciones de un producto requiera de pasos similares que sólo varían en los detalles.

**VENTAJAS**

- Se puede construir objetos paso a paso, aplazar pasos de la construcción o ejecutar pasos de forma recursiva.
- Se puede reutilizar el mismo código de construcción al construir varias representaciones de productos.
- Principio de responsabilidad única. Puedes aislar un código de construcción complejo de la lógica de negocio del producto.

**DESVENTAJAS**
-  La complejidad general del código aumenta, ya que el patrón exige la creación de varias clases nuevas.

# 2. PATRONES ESTRUCTURALES 

***

Los patrones estructurales explican cómo ensamblar objetos y clases en estructuras más grandes, a la vez que se mantiene la flexibilidad y eficiencia de estas estructuras.

 ## 2.1 Flyweight

Es un patrón de diseño estructural que te permite mantener más objetos dentro de la cantidad disponible de RAM compartiendo las partes comunes del estado entre varios objetos en lugar de mantener toda la información en cada objeto.

**FLYWEIGHT Y LA INMUTABILIDAD**

Debido a que el mismo objeto flyweight puede utilizarse en distintos contextos, debemos asegurar de que su estado no se pueda modificar. Un objeto flyweight debe inicializar su estado una sola vez a través de parámetros del constructor. 
No debe exponer ningún método set (modificador) o campo público a otros objetos.

**FÁBRICA FLYWEIGHT**

Para un acceso más cómodo a varios objetos flyweight, podemos crear un método fábrica que gestione un grupo de objetos flyweight existentes. El método acepta el estado intrínseco del flyweight deseado por un cliente, busca un objeto flyweight existente que coincida con este estado y lo devuelve si lo encuentra. Si no, crea un nuevo objeto flyweight y lo añade al grupo.

Existen muchas opciones para colocar este método. El lugar más obvio es un contenedor flyweight. Alternativamente, podríamos crear un nueva clase fábrica y hacer estático el método fábrica para colocarlo dentro de una clase flyweight real.

**ESTRUCTURA**

![estructura flyweith](https://refactoring.guru/images/patterns/diagrams/flyweight/structure.png)

1. El patrón Flyweight es simplemente una optimización. Antes de aplicarlo, debemos asegurar que nuestro programa tenga un problema de consumo de RAM provocado por tener una gran cantidad de objetos similares en la memoria al mismo tiempo. Aseguraremos de que este problema no se pueda solucionar de otra forma sensata.
2. La clase Flyweight contiene la parte del estado del objeto original que pueden compartir varios objetos. El mismo objeto flyweight puede utilizarse en muchos contextos diferentes. El estado almacenado dentro de un objeto flyweight se denomina _intrínseco_, mientras que al que se pasa a sus métodos se le llama _extrínseco_.
3. La clase Contexto contiene el estado extrínseco, único en todos los objetos originales. Cuando un contexto se empareja con uno de los objetos flyweight, representa el estado completo del objeto original.
4. Normalmente, el comportamiento del objeto original permanece en la clase flyweight. En este caso, quien invoque un método del objeto flyweight debe también pasar las partes adecuadas del estado extrínseco dentro de los parámetros del método. Por otra parte, el comportamiento se puede mover a la clase de contexto, que utilizará el objeto flyweight vinculado como mero objeto de datos.
5. El Cliente calcula o almacena el estado extrínseco de los objetos flyweight. Desde la perspectiva del cliente, un flyweight es un objeto plantilla que puede configurarse durante el tiempo de ejecución pasando información contextual dentro de los parámetros de sus métodos.
6. La Fábrica flyweight gestiona un grupo de objetos flyweight existentes. Con la fábrica, los clientes no crean objetos flyweight directamente. En lugar de eso, invocan a la fábrica, pasándole partes del estado intrínseco del objeto flyweight deseado. La fábrica revisa objetos flyweight creados previamente y devuelve uno existente que coincida con los criterios de búsqueda, o bien crea uno nuevo si no encuentra nada.

**APLICABILIDAD** 

 Utiliza el patrón Flyweight únicamente cuando tu programa deba soportar una enorme cantidad de objetos que apenas quepan en la RAM disponible.

 La ventaja de aplicar el patrón depende en gran medida de cómo y dónde se utiliza. Resulta más útil cuando:

- la aplicación necesita generar una cantidad enorme de objetos similares
- esto consume toda la RAM disponible de un dispositivo objetivo
- los objetos contienen estados duplicados que se pueden extraer y compartir entre varios objetos

**CÓMO IMPLEMENTARLO**

1. Divide los campos de una clase que se convertirá en flyweight en dos partes: 
_el estado intrínseco:_ los campos que contienen información invariable duplicada a través de varios objetos
_el estado extrínseco:_ los campos que contienen información contextual única de cada objeto

2. Deja los campos que representan el estado intrínseco en la clase, pero asegúrate de que sean inmutables. Deben llevar sus valores iniciales únicamente dentro del constructor.

3. Repasa los métodos que utilizan campos del estado extrínseco. Para cada campo utilizado en el método, introduce un nuevo parámetro y utilízalo en lugar del campo.

4. Opcionalmente, crea una clase fábrica para gestionar el grupo de objetos flyweight, buscando uno existente antes de crear uno nuevo. Una vez que la fábrica esté en su sitio, los clientes sólo deberán solicitar objetos flyweight a través de ella. Deberán describir el flyweight deseado pasando su estado intrínseco a la fábrica.

4. El cliente deberá almacenar o calcular valores del estado extrínseco (contexto) para poder invocar métodos de objetos flyweight. Por comodidad, el estado extrínseco puede moverse a una clase contexto separada junto con el campo referenciador del flyweight.

**VENTAJAS** 

Puedes ahorrar mucha RAM, siempre que tu programa tenga toneladas de objetos similares.

**DESVENTAJAS** 

Puede que estés cambiando RAM por ciclos CPU cuando deba calcularse de nuevo parte de la información de contexto cada vez que alguien invoque un método flyweight.

 El código se complica mucho. Los nuevos miembros del equipo siempre estarán preguntándose por qué el estado de una entidad se separó de tal manera.

** Relaciones con otros patrones**

Puedes implementar nodos de hoja compartidos del árbol Composite como Flyweights para ahorrar memoria RAM.

- Flyweight muestra cómo crear muchos pequeños objetos, mientras que Facade muestra cómo crear un único objeto que represente un subsistema completo.

- Flyweight podría asemejarse a Singleton si de algún modo pudieras reducir todos los estados compartidos de los objetos a un único objeto flyweight. Pero existen dos diferencias fundamentales entre estos patrones:

Solo debe haber una instancia Singleton, mientras que una clase Flyweight puede tener varias instancias con distintos estados intrínsecos.
El objeto Singleton puede ser mutable. Los objetos flyweight son inmutables.

**EJEMPLO DE USO DE PATRON EN C#**

**_Ejemplos de uso:_** El patrón Flyweight tiene un único propósito: minimizar el consumo de memoria. Si tu programa no tiene problemas de escasez de RAM, puedes ignorar este patrón por una temporada.

**_Identificación:_** El patrón Flyweight puede reconocerse por un método de creación que devuelve objetos guardados en caché en lugar de crear objetos nuevos.

**Código**

```
using System;
using System.Collections.Generic;
using System.Linq;

```

> _Usar la biblioteca Json.NET_

```
using Newtonsoft.Json;

namespace RefactoringGuru.DesignPatterns.Flyweight.Conceptual
{

```

> _Flyweight almacena una parte común del estado (también llamada estado intrínseco) que pertenece a múltiples entidades comerciales reales. El Flyweight acepta el resto del estado (estado extrínseco, único para cada entidad) a través de sus parámetros de método._

```
    public class Flyweight
    {
        private Car _sharedState;

        public Flyweight(Car car)
        {
            this._sharedState = car;
        }

        public void Operation(Car uniqueState)
        {
            string s = JsonConvert.SerializeObject(this._sharedState);
            string u = JsonConvert.SerializeObject(uniqueState);
            Console.WriteLine($"Flyweight: Displaying shared {s} and unique {u} state.");
        }
    }
```
> _Flyweight Factory crea y gestiona los objetos Flyweight. Asegura que los pesos mosca se compartan correctamente. Cuando el cliente solicita un peso mosca, la fábrica devuelve una instancia existente o crea una nueva, si aún no existe._

```
    public class FlyweightFactory
    {
        private List<Tuple<Flyweight, string>> flyweights = new List<Tuple<Flyweight, string>>();

        public FlyweightFactory(params Car[] args)
        {
            foreach (var elem in args)
            {
                flyweights.Add(new Tuple<Flyweight, string>(new Flyweight(elem), this.getKey(elem)));
            }
        }
```
> _Devuelve el hash de cadena de Flyweight para un estado determinado._

```
   public string getKey(Car key)
        {
            List<string> elements = new List<string>();

            elements.Add(key.Model);
            elements.Add(key.Color);
            elements.Add(key.Company);

            if (key.Owner != null && key.Number != null)
            {
                elements.Add(key.Number);
                elements.Add(key.Owner);
            }

            elements.Sort();

            return string.Join("_", elements);
        }
```

> _Devuelve un flyweights existente con un estado determinado o crea uno nuevo._

```
       public Flyweight GetFlyweight(Car sharedState)
        {
            string key = this.getKey(sharedState);

            if (flyweights.Where(t => t.Item2 == key).Count() == 0)
            {
                Console.WriteLine("FlyweightFactory: Can't find a flyweight, creating new one.");
                this.flyweights.Add(new Tuple<Flyweight, string>(new Flyweight(sharedState), key));
            }
            else
            {
                Console.WriteLine("FlyweightFactory: Reusing existing flyweight.");
            }
            return this.flyweights.Where(t => t.Item2 == key).FirstOrDefault().Item1;
        }

        public void listFlyweights()
        {
            var count = flyweights.Count;
            Console.WriteLine($"\nFlyweightFactory: I have {count} flyweights:");
            foreach (var flyweight in flyweights)
            {
                Console.WriteLine(flyweight.Item2);
            }
        }
    }

    public class Car
    {
        public string Owner { get; set; }

        public string Number { get; set; }

        public string Company { get; set; }

        public string Model { get; set; }

        public string Color { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {

```

> _El código del cliente generalmente crea un montón de flyweights precargados en la etapa de inicialización de la aplicación._

```
     var factory = new FlyweightFactory(
                new Car { Company = "Chevrolet", Model = "Camaro2018", Color = "pink" },
                new Car { Company = "Mercedes Benz", Model = "C300", Color = "black" },
                new Car { Company = "Mercedes Benz", Model = "C500", Color = "red" },
                new Car { Company = "BMW", Model = "M5", Color = "red" },
                new Car { Company = "BMW", Model = "X6", Color = "white" }
            );
            factory.listFlyweights();

            addCarToPoliceDatabase(factory, new Car {
                Number = "CL234IR",
                Owner = "James Doe",
                Company = "BMW",
                Model = "M5",
                Color = "red"
            });

            addCarToPoliceDatabase(factory, new Car {
                Number = "CL234IR",
                Owner = "James Doe",
                Company = "BMW",
                Model = "X1",
                Color = "red"
            });

            factory.listFlyweights();
        }

        public static void addCarToPoliceDatabase(FlyweightFactory factory, Car car)
        {
            Console.WriteLine("\nClient: Adding a car to database.");

            var flyweight = factory.GetFlyweight(new Car {
                Color = car.Color,
                Model = car.Model,
                Company = car.Company
            });
```
> _El código del cliente almacena o calcula el estado extrínseco y lo pasa a los métodos de flyweight._

```

 flyweight.Operation(car);
        }
    }
}

```

**> _Resultado de la ejecución_**


```
FlyweightFactory: I have 5 flyweights:
Camaro2018_Chevrolet_pink
black_C300_Mercedes Benz
C500_Mercedes Benz_red
BMW_M5_red
BMW_white_X6

Client: Adding a car to database.
FlyweightFactory: Reusing existing flyweight.
Flyweight: Displaying shared {"Owner":null,"Number":null,"Company":"BMW","Model":"M5","Color":"red"} and unique {"Owner":"James Doe","Number":"CL234IR","Company":"BMW","Model":"M5","Color":"red"} state.

Client: Adding a car to database.
FlyweightFactory: Can't find a flyweight, creating new one.
Flyweight: Displaying shared {"Owner":null,"Number":null,"Company":"BMW","Model":"X1","Color":"red"} and unique {"Owner":"James Doe","Number":"CL234IR","Company":"BMW","Model":"X1","Color":"red"} state.

FlyweightFactory: I have 6 flyweights:
Camaro2018_Chevrolet_pink
black_C300_Mercedes Benz
C500_Mercedes Benz_red
BMW_M5_red
BMW_white_X6
BMW_red_X1

```

 ## 2.2 Adapter 

Es un patrón de diseño estructural que permite la colaboración entre objetos con interfaces incompatibles, permite que trabajen juntas clases con interfaces incompatibles.

Para ello, un objeto adaptador reenvía al otro objeto los datos que recibe (a través de los métodos que implementa, definidos en una clase abstracta o interface) tras manipularlos en caso necesario.

**ESTRUCTURA**

- Adaptador de objetos

Esta implementación utiliza el principio de composición de objetos: el adaptador implementa la interfaz de un objeto y envuelve el otro. Puede implementarse en todos los lenguajes de programación populares.

![Estructura Adapter](https://refactoring.guru/images/patterns/diagrams/adapter/structure-object-adapter.png)

1. La clase **Cliente** contiene la lógica de negocio existente del programa.
2. La Interfaz con el **Cliente** describe un protocolo que otras clases deben seguir para poder colaborar con el código cliente.
3. **Servicio** es alguna clase útil (normalmente de una tercera parte o heredada). El cliente no puede utilizar directamente esta clase porque tiene una interfaz incompatible.
4. La clase **Adaptadora** es capaz de trabajar tanto con la clase cliente como con la clase de servicio: implementa la interfaz con el cliente, mientras envuelve el objeto de la clase de servicio. La clase adaptadora recibe llamadas del cliente a través de la interfaz adaptadora y las traduce en llamadas al objeto envuelto de la clase de servicio, pero en un formato que pueda comprender.
5. El código cliente no se acopla a la clase adaptadora concreta siempre y cuando funcione con la clase adaptadora a través de la interfaz con el cliente. Gracias a esto, puedes introducir nuevos tipos de adaptadores en el programa sin descomponer el código cliente existente. Esto puede resultar útil cuando la interfaz de la clase de servicio se cambia o sustituye, ya que puedes crear una nueva clase adaptadora sin cambiar el código cliente.

**Clase adaptadora**

Esta implementación utiliza la herencia, porque la clase adaptadora hereda interfaces de ambos objetos al mismo tiempo. Ten en cuenta que esta opción sólo puede implementarse en lenguajes de programación que soporten la herencia múltiple.

![clase adaptadora](https://refactoring.guru/images/patterns/diagrams/adapter/structure-class-adapter.png)

1. La **Clase adaptadora** no necesita envolver objetos porque hereda comportamientos tanto de la clase cliente como de la clase de servicio. La adaptación tiene lugar dentro de los métodos sobrescritos. La clase adaptadora resultante puede utilizarse en lugar de una clase cliente existente.

**APLICABILIDAD**

Utiliza la clase adaptadora cuando quieras usar una clase existente, pero cuya interfaz no sea compatible con el resto del código.
 El patrón Adapter te permite crear una clase intermedia que sirva como traductora entre tu código y una clase heredada, una clase de un tercero o cualquier otra clase con una interfaz extraña.

 Utiliza el patrón cuando quieras reutilizar varias subclases existentes que carezcan de alguna funcionalidad común que no pueda añadirse a la superclase.
 Puedes extender cada subclase y colocar la funcionalidad que falta, dentro de las nuevas clases hijas. No obstante, deberás duplicar el código en todas estas nuevas clases, lo cual huele muy mal.

**VENTAJAS**
 Principio de responsabilidad única. Puedes separar la interfaz o el código de conversión de datos de la lógica de negocio primaria del programa.
 
Principio de abierto/cerrado. Puedes introducir nuevos tipos de adaptadores al programa sin descomponer el código cliente existente, siempre y cuando trabajen con los adaptadores a través de la interfaz con el cliente.

**DESVENTAJAS**

 La complejidad general del código aumenta, ya que debes introducir un grupo de nuevas interfaces y clases. En ocasiones resulta más sencillo cambiar la clase de servicio de modo que coincida con el resto de tu código.

**RELACIONES CON OTROS PATRONES**

Bridge suele diseñarse por anticipado, lo que te permite desarrollar partes de una aplicación de forma independiente entre sí. Por otro lado, **Adapter** se utiliza habitualmente con una aplicación existente para hacer que unas clases que de otro modo serían incompatibles, trabajen juntas sin problemas.

**Adapter** cambia la interfaz de un objeto existente mientras que **Decorator** mejora un objeto sin cambiar su interfaz. Además, **Decorator** soporta la composición recursiva, lo cual no es posible al utilizar **Adapter**.

**Adapter** proporciona una interfaz diferente al objeto envuelto, Proxy le proporciona la misma interfaz y **Decorator** le proporciona una interfaz mejorada.

**Facade** define una nueva interfaz para objetos existentes, mientras que **Adapter** intenta hacer que la interfaz existente sea utilizable. Normalmente **Adapter** sólo envuelve un objeto, mientras que **Facade** trabaja con todo un subsistema de objetos.

**EJEMPLO DE USO DEL PATRÓN EN RUBY**

Este ejemplo ilustra la estructura del patrón de diseño Adapter. Se centra en responder las siguientes preguntas:

¿De qué clases se compone?
¿Qué papeles juegan esas clases?
¿De qué forma se relacionan los elementos del patrón?

> _El destino define la interfaz específica del dominio utilizada por el código del cliente_

```
class Target
```
> _Retorna String_

```
  def request
    'Target: The default target\'s behavior.'
  end
end
```

> _El Adaptee contiene algunos comportamientos útiles, pero su interfaz es incompatible con el código de cliente existente._

```class Adaptee
  # @return [String]
  def specific_request
    '.eetpadA eht fo roivaheb laicepS'
  end
end
```

> _El adaptador hace que la interfaz del Adaptee sea compatible con la interfaz de Target._

```class Adapter < Target
  # @param [Adaptee] adaptee
  def initialize(adaptee)
    @adaptee = adaptee
  end

  def request
    "Adapter: (TRANSLATED) #{@adaptee.specific_request.reverse!}"
  end
end
```
> _El código de cliente admite todas las clases que siguen la interfaz de Target._

```
def client_code(target)
  print target.request
end

puts 'Client: I can work just fine with the Target objects:'
target = Target.new
client_code(target)
puts "\n\n"

adaptee = Adaptee.new
puts 'Client: The Adaptee class has a weird interface. See, I don\'t understand it:'
puts "Adaptee: #{adaptee.specific_request}"
puts "\n"

puts 'Client: But I can work with it via the Adapter:'
adapter = Adapter.new(adaptee)
client_code(adapter)

```

> _Salida_

```
Client: I can work just fine with the Target objects:
Target: The default target's behavior.

Client: The Adaptee class has a weird interface. See, I don't understand it:
Adaptee: .eetpadA eht fo roivaheb laicepS

Client: But I can work with it via the Adapter:
Adapter: (TRANSLATED) Special behavior of the Adaptee.
```

# 3. PATRONES DE COMPORTAMIENTO

Los patrones de comportamiento tratan con algoritmos y la asignación de responsabilidades entre objetos.

## 3.1 Template Method - Método Plantilla

Es un patrón de diseño de comportamiento que define el esqueleto de un algoritmo en la superclase pero permite que las subclases sobrescriban pasos del algoritmo sin cambiar su estructura. 

**ESTRUCTURA** 

![ESTRUCTURA TEMPLATE](https://refactoring.guru/images/patterns/diagrams/template-method/structure.png)

1. La Clase Abstracta declara métodos que actúan como pasos de un algoritmo, así como el propio método plantilla que invoca estos métodos en un orden específico. Los pasos pueden declararse abstractos o contar con una implementación por defecto.

2. Las Clases Concretas pueden sobrescribir todos los pasos, pero no el propio método plantilla.

**APLICABILIDAD** 

Utiliza el patrón Template Method cuando se quiere permitir a los clientes que extiendan únicamente pasos particulares de un algoritmo, pero no todo el algoritmo o su estructura.

 El patrón Template Method permite convertir un algoritmo monolítico en una serie de pasos individuales que se pueden extender fácilmente con subclases, manteniendo intacta la estructura definida en una superclase.

 Utiliza el patrón cuando tengas muchas clases que contengan algoritmos casi idénticos, pero con algunas diferencias mínimas. Como resultado, puede que se tenga que modificar todas las clases cuando el algoritmo cambie.

 Cuando se convierte un algoritmo así en un método plantilla, también puedes elevar los pasos con implementaciones similares a una superclase, eliminando la duplicación del código. El código que varía entre subclases puede permanecer en las subclases.

**COMO IMPLEMENTARLO**

1. Analiza el algoritmo objetivo para ver si puedes dividirlo en pasos. Considera qué pasos son comunes a todas las subclases y cuáles siempre serán únicos.

2. Crea la clase base abstracta y declara el método plantilla y un grupo de métodos abstractos que representen los pasos del algoritmo. Perfila la estructura del algoritmo en el método plantilla ejecutando los pasos correspondientes. Considera declarar el método plantilla como final para evitar que las subclases lo sobrescriban.

3. No hay problema en que todos los pasos acaben siendo abstractos. Sin embargo, a algunos pasos les vendría bien tener una implementación por defecto. Las subclases no tienen que implementar esos métodos.

4. Piensa en añadir ganchos entre los pasos cruciales del algoritmo.

5. Para cada variación del algoritmo, crea una nueva subclase concreta. Ésta debe implementar todos los pasos abstractos, pero también puede sobrescribir algunos de los opcionales.

**VENTAJAS** 

- Puede permitir a los clientes que sobrescriban tan solo ciertas partes de un algoritmo grande, para que les afecten menos los cambios que tienen lugar en otras partes del algoritmo.
- Puede colocar el código duplicado dentro de una superclase.

**DESVENTAJAS** 

-  Algunos clientes pueden verse limitados por el esqueleto proporcionado de un algoritmo.
-  Puede que violes el principio de sustitución de Liskov suprimiendo una implementación por defecto de un paso a través de una subclase.
-  Los métodos plantilla tienden a ser más difíciles de mantener cuantos más pasos tengan. 

**EJEMPLO IMPLEMENTADO EN PHP**

En este ejemplo, el patrón Template Method define el esqueleto del algoritmo de publicación de mensajes en redes sociales. Cada subclase representa una red social separada e implementa todos los pasos de forma diferente, pero reutiliza el algoritmo base.


```
<?php

namespace RefactoringGuru\TemplateMethod\RealWorld;
```

> _La clase abstracta define el método de la plantilla y declara todos sus pasos.._


```
abstract class SocialNetwork
{
    protected $username;

    protected $password;

    public function __construct(string $username, string $password)
    {
        $this->username = $username;
        $this->password = $password;
    }
```

> _El método de plantilla real llama a pasos abstractos en un orden específico. Una subclase puede implementar todos los pasos, permitiendo que este método realmente publicar algo en una red social._

```
 public function post(string $message): bool
    {
```
> _Autentíquese antes de publicar. Cada red utiliza un método de autenticación diferente_

```
if ($this->logIn($this->username, $this->password)) {
```

> _Envía los datos de la publicación. Todas las redes tienen diferentes API._

```
      $result = $this->sendData($message);
            // ...
            $this->logOut();

            return $result;
        }

        return false;
    }
```

> _Los pasos se declaran abstractos para obligar a las subclases a implementarlos todos._

```
   abstract public function logIn(string $userName, string $password): bool;

    abstract public function sendData(string $message): bool;

    abstract public function logOut(): void;
}
```

> _
Esta clase concreta implementa la API de Facebook (está bien, pretende)._

```
class Facebook extends SocialNetwork
{
    public function logIn(string $userName, string $password): bool
    {
        echo "\nChecking user's credentials...\n";
        echo "Name: " . $this->username . "\n";
        echo "Password: " . str_repeat("*", strlen($this->password)) . "\n";

        simulateNetworkLatency();

        echo "\n\nFacebook: '" . $this->username . "' has logged in successfully.\n";

        return true;
    }

    public function sendData(string $message): bool
    {
        echo "Facebook: '" . $this->username . "' has posted '" . $message . "'.\n";

        return true;
    }

    public function logOut(): void
    {
        echo "Facebook: '" . $this->username . "' has been logged out.\n";
    }
}
```

> _Esta clase concreta e implementa la API de Twitter._

```
class Twitter extends SocialNetwork
{
    public function logIn(string $userName, string $password): bool
    {
        echo "\nChecking user's credentials...\n";
        echo "Name: " . $this->username . "\n";
        echo "Password: " . str_repeat("*", strlen($this->password)) . "\n";

        simulateNetworkLatency();

        echo "\n\nTwitter: '" . $this->username . "' has logged in successfully.\n";

        return true;
    }

    public function sendData(string $message): bool
    {
        echo "Twitter: '" . $this->username . "' has posted '" . $message . "'.\n";

        return true;
    }

    public function logOut(): void
    {
        echo "Twitter: '" . $this->username . "' has been logged out.\n";
    }
}
```

> _Una pequeña función de ayuda que hace que los tiempos de espera parezcan reales._

```
{
    $i = 0;
    while ($i < 5) {
        echo ".";
        sleep(1);
        $i++;
    }
}
```

> _Código del cliente_

```
echo "Username: \n";
$username = readline();
echo "Password: \n";
$password = readline();
echo "Message: \n";
$message = readline();

echo "\nChoose the social network to post the message:\n" .
    "1 - Facebook\n" .
    "2 - Twitter\n";
$choice = readline();
```

> _ 
Ahora, creamos un objeto de red social adecuado y enviemos el mensaje._

```
if ($choice == 1) {
    $network = new Facebook($username, $password);
} elseif ($choice == 2) {
    $network = new Twitter($username, $password);
} else {
    die("Sorry, I'm not sure what you mean by that.\n");
}
$network->post($message);
```

> _**Salida**_

```
Username:
> neo
Password:
> 123123
Message:
> What is the Matrix?

Choose the social network to post the message:
1 - Facebook
2 - Twitter
> 1

Checking user's credentials...
Name: neo
Password: ******
.....

Facebook: 'neo' has logged in successfully.
Facebook: 'neo' has posted 'What is the Matrix?'.
Facebook: 'neo' has been logged out.
```

**RELACIONES CON OTROS PATRONES**

- Factory Method es una especialización del Template Method. Al mismo tiempo, un Factory Method puede servir como paso de un gran Template Method.

- Template Method se basa en la herencia: te permite alterar partes de un algoritmo extendiendo esas partes en subclases. Strategy se basa en la composición: puedes alterar partes del comportamiento del objeto suministrándole distintas estrategias que se correspondan con ese comportamiento. Template Method trabaja al nivel de la clase, por lo que es estático. Strategy trabaja al nivel del objeto, permitiéndote cambiar los comportamientos durante el tiempo de ejecución

## 3.2 VISITOR - Visitante

Es un patrón de diseño de comportamiento que te permite separar algoritmos de los objetos sobre los que operan. Describe una forma de añadir nuevas operaciones a las estructuras de los objetos existentes sin modificar dichas estructuras. Gracias a esta propiedad, el visitor pattern es una manera de implementar el Principio Abierto-Cerrado (OCP). Este principio de desarrollo de software, orientado a objetos, se basa en el hecho de que todas las unidades de software, como los módulos, clases o métodos, están simultáneamente abiertas para extensiones y cerradas para modificaciones.

**ESTRUCTURA** 

![estructura visitor](https://refactoring.guru/images/patterns/diagrams/visitor/structure-es.png)

1. La interfaz Visitante declara un grupo de métodos visitantes que pueden tomar elementos concretos de una estructura de objetos como argumentos. Estos métodos pueden tener los mismos nombres si el programa está escrito en un lenguaje que soporte la sobrecarga, pero los tipos de sus parámetros deben ser diferentes.
2. Cada Visitante Concreto implementa varias versiones de los mismos comportamientos, personalizadas para las distintas clases de elemento concreto.
3. La interfaz Elemento declara un método para “aceptar” visitantes. Este método deberá contar con un parámetro declarado con el tipo de la interfaz visitante.
4. Cada Elemento Concreto debe implementar el método de aceptación. El propósito de este método es redirigir la llamada al método adecuado del visitante correspondiente a la clase de elemento actual. Piensa que, aunque una clase base de elemento implemente este método, todas las subclases deben sobrescribir este método en sus propias clases e invocar el método adecuado en el objeto visitante.
5. El Cliente representa normalmente una colección o algún otro objeto complejo (por ejemplo, un árbol Composite). A menudo, los clientes no son conscientes de todas las clases de elemento concreto porque trabajan con objetos de esa colección a través de una interfaz abstracta.

**APLICABILIDAD**

- Utiliza el patrón Visitor cuando necesites realizar una operación sobre todos los elementos de una compleja estructura de objetos (por ejemplo, un árbol de objetos).
- Utiliza el patrón Visitor para limpiar la lógica de negocio de comportamientos auxiliares.
- Utiliza el patrón cuando un comportamiento solo tenga sentido en algunas clases de una jerarquía de clases, pero no en otras.

**VENTAJAS**
- Principio de abierto/cerrado. Puedes introducir un nuevo comportamiento que puede funcionar con objetos de clases diferentes sin cambiar esas clases.
-  Principio de responsabilidad única. Puedes tomar varias versiones del mismo comportamiento y ponerlas en la misma clase.
- Un objeto visitante puede acumular cierta información útil mientras trabaja con varios objetos. Esto puede resultar útil cuando quieras atravesar una compleja estructura de objetos, como un árbol de objetos, y aplicar el visitante a cada objeto de esa estructura.

**DESVENTAJAS**

 - Debes actualizar todos los visitantes cada vez que una clase se añada o elimine de la jerarquía de elementos.
 - Los visitantes pueden carecer del acceso necesario a los campos y métodos privados de los elementos con los que se supone que deben trabajar.

**RELACIONES CON OTROS PATRONES**

- Puedes tratar a Visitor como una versión potente del patrón Command. Sus objetos pueden ejecutar operaciones sobre varios objetos de distintas clases.

- Puedes utilizar el patrón Visitor para ejecutar una operación sobre un árbol Composite entero.

- Puedes utilizar Visitor junto con Iterator para recorrer una estructura de datos compleja y ejecutar alguna operación sobre sus elementos, incluso aunque todos tengan clases distintas.

**EJEMPLO EN PHYTON**

Este ejemplo ilustra la estructura del patrón de diseño Visitor. Se centra en responder las siguientes preguntas:

¿De qué clases se compone?
¿Qué papeles juegan esas clases?
¿De qué forma se relacionan los elementos del patrón?

> _La interfaz del componente declara un método "accept" que debe tomar la interfaz de visitante base como argumento_

```
class Component
```

```
 def accept(_visitor)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end
end
```
> _Cada componente concreto debe implementar el método `accept` de tal manera que llame al método del visitante correspondiente a la clase del componente_

```
class ConcreteComponentA < Component
```

> _Tener en cuenta que estamos llamando a `visitConcreteComponentA`, que coincide con el nombre de la clase actual. De esta forma le hacemos saber al visitante la clase del componente con el que trabaja._

```
  def accept(visitor)
    visitor.visit_concrete_component_a(self)
  end
```

> _ Los componentes especificos pueden tener métodos especiales que no existen en su base clase o interfaz. El visitante todavía puede utilizar estos métodos ya que es consciente de la clase concreta del componente._

```
  def exclusive_method_of_concrete_component_a
    'A'
  end
end
```
> _Lo mismo aquí: visit_concrete_component_b => ConcreteComponentB_

```
class ConcreteComponentB < Component
```

> _# @param [visitante] visitante_

```
  def accept(visitor)
    visitor.visit_concrete_component_b(self)
  end

  def special_method_of_concrete_component_b
    'B'
  end
end
```

> _La interfaz de visitante declara un conjunto de métodos de visita que corresponden a clases de componentes. La firma de un método de visita permite al visitante identificar la clase exacta del componente con el que está tratando._

```
class Visitor
  # @abstract
  #
  # @param [ConcreteComponentA] element
  def visit_concrete_component_a(_element)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end

  # @abstract
  #
  # @param [ConcreteComponentB] element
  def visit_concrete_component_b(_element)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end
end
```

> _Los visitantes concretos implementan varias versiones del mismo algoritmo, que pueden funcionar con todas las clases de componentes concretos.
Se puede experimentar el mayor beneficio del patrón de visitante cuando lo usa con una estructura de objeto compleja, como un árbol compuesto. En este caso, puede ser útil para almacenar algún estado intermedio del algoritmo mientras ejecutar los métodos del visitante sobre varios objetos de la estructura._

```
class ConcreteVisitor1 < Visitor
  def visit_concrete_component_a(element)
    puts "#{element.exclusive_method_of_concrete_component_a} + #{self.class}"
  end

  def visit_concrete_component_b(element)
    puts "#{element.special_method_of_concrete_component_b} + #{self.class}"
  end
end

class ConcreteVisitor2 < Visitor
  def visit_concrete_component_a(element)
    puts "#{element.exclusive_method_of_concrete_component_a} + #{self.class}"
  end

  def visit_concrete_component_b(element)
    puts "#{element.special_method_of_concrete_component_b} + #{self.class}"
  end
end

```

> _El código de cliente puede ejecutar operaciones de visitante sobre cualquier conjunto de elementos sin averiguar sus clases concretas. La operación de aceptación dirige una llamada a la operación apropiada en el objeto visitante_

```
  components.each do |component|
    component.accept(visitor)
  end
  # ...
end

components = [ConcreteComponentA.new, ConcreteComponentB.new]

puts 'The client code works with all visitors via the base Visitor interface:'
visitor1 = ConcreteVisitor1.new
client_code(components, visitor1)

puts 'It allows the same client code to work with different types of visitors:'
visitor2 = ConcreteVisitor2.new
client_code(components, visitor2)

```

> _Salida_

```
The client code works with all visitors via the base Visitor interface:
A + ConcreteVisitor1
B + ConcreteVisitor1
It allows the same client code to work with different types of visitors:
A + ConcreteVisitor2
B + ConcreteVisitor2
```

> # Bibliografía: 

https://refactoring.guru/es/design-patterns/singleton/ruby/example#example-1
https://refactoring.guru/es/design-patterns/factory-method/python/example
https://www.geeksforgeeks.org/factory-method-python-design-patterns/
https://stackabuse.com/the-factory-method-design-pattern-in-python/
https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/visitor-pattern/
https://refactoring.guru/es/design-patterns/visitor
https://refactoring.guru/es/design-patterns/template-method
https://refactoring.guru/es/design-patterns/template-method/php/example#example-1
https://refactoring.guru/images/patterns/diagrams/visitor/structure-es.png


> # Link del video

https://vimeo.com/509027989