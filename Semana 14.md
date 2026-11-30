# GUÍA DEL ESTUDIANTE — SESIÓN 13

**Lideratec Academy | Programación Orientada a Objetos | Java 21**

## Propósito de la clase

En esta sesión construiremos una aplicación sencilla de consola para representar objetos que comparten características, aunque necesitan comportamientos diferentes. Pensemos en una empresa: un empleado administrativo y un directivo tienen información común, pero sus pagos no necesariamente se calculan igual. Si repetimos atributos y fórmulas en cada clase, será más difícil mantener el programa. La herencia permite aprovechar una superclase sin perder lo particular de cada subclase; la sobrescritura permite especializar un método manteniendo su nombre y contrato. Más adelante, una figura genérica nos ayudará a comprender por qué algunas clases deben ser abstractas: no tiene sentido calcular el área de una figura sin conocer su forma. Por último, veremos por qué una interfaz es útil para expresar capacidades compartidas por objetos diferentes, como un ave y un dron que pueden despegar. Trabajaremos paso a paso en IntelliJ IDEA con JDK 21, construiremos cada clase en microbloques y comprobaremos resultados concretos en consola. La meta no es memorizar palabras reservadas, sino poder explicar qué problema resuelve cada relación, predecir su comportamiento y corregir errores de compilación de forma argumentada.

## Resultado de aprendizaje

Al concluir podrás crear una superclase y una subclase usando extends, justificar la inicialización mediante super, diferenciar sobreescritura de una firma nueva y decidir cuándo una clase abstracta ofrece el contrato adecuado. También podrás implementar interfaces y ejecutar métodos a través de referencias del tipo general. La evidencia de dominio no será solo que la consola imprima un número: deberás explicar qué método se eligió, por qué un método abstracto exige implementación y por qué la capacidad Volador no obliga a relacionar un dron con un ave mediante herencia de clases.

**Desempeños observables:** construir jerarquías; usar `super`; sobrescribir métodos; modelar abstracciones; implementar interfaces; predecir salidas; corregir errores.

**Criterio de dominio:** explicar verbalmente una decisión de diseño y mostrar su evidencia de compilación y ejecución.

## Antes de iniciar

**Debes saber:** declarar clases, campos, constructores, métodos, arreglos y método `main`. **Necesitas:** JDK 21, IntelliJ IDEA (Community o Ultimate) y terminal integrada. **No necesitas:** Maven, Tomcat, JSP, bases de datos ni librerías externas.

### Ruta A — ya tienes JDK 21

En la terminal ejecuta `java -version` y `javac -version`: ambas deben mostrar versión 21. En IntelliJ verifica File > Project Structure > Project SDK y selecciona JDK 21.

### Ruta B — equipo sin entorno

Instala un JDK 21 compatible y IntelliJ IDEA desde sus páginas oficiales. Abre IntelliJ > New Project > Java > selecciona JDK 21 > Build system: IntelliJ > Create. Usa nombre `Sesion13Herencia`.

### Crear el primer ejemplo

Para cada EJxx crea un proyecto Java nuevo `EJxx` (o una carpeta con `src`). Dentro de `src`, crea el archivo `Main.java` mediante clic derecho > New > Java Class > Main. **En este laboratorio las clases auxiliares no son `public` y pueden coexistir en `Main.java`; la única clase pública es Main.** No agregues `package`. En la consola del directorio `src` puedes ejecutar `javac -encoding UTF-8 Main.java` y luego `java Main`. En IntelliJ, clic en el triángulo junto a `main` > Run.

## Ruta de 120 minutos

| Minutos | Trabajo |

|---|---|

| 0–10 | Apertura, problema de duplicación, verificación de JDK |

| 10–28 | EJ01: herencia y constructores; T01 guiada |

| 28–45 | EJ02: @Override y super; T02 guiada |

| 45–65 | EJ03: clase abstracta y fórmulas; T03 guiada |

| 65–77 | Pausa académica / preguntas y predicciones |

| 77–92 | EJ05: interfaz y dos implementaciones; T05 guiada |

| 92–108 | EJ07: integración dirigida y lectura de la salida |

| 108–120 | Diagnóstico, evaluación breve y cierre |



**Trabajo autónomo:** EJ04 y T04 (polimorfismo), EJ06 y T06 (interfaces múltiples), T07 (extensión integradora). EJ07 se comienza en aula y puede terminarse en casa.

## Convenciones de los ejemplos

Cada ejemplo usa un proyecto separado que contiene `src/Main.java`. Los bloques se escriben **en orden** dentro de ese archivo, dejando una línea en blanco. Aunque el bloque `public class Main` se incorpora al final, IntelliJ puede mostrar un error temporal mientras se construye el proyecto; compila únicamente después de completar todos los bloques. Es importante que no copies solo el fragmento de una clase y esperes una ejecución completa.


---
# EJ01 — Eliminar duplicación con herencia

**Objetivo técnico.** Dos perfiles de una empresa comparten nombre y sueldo, pero un directivo además administra un área. Primero construiremos la superclase Empleado, después especializaremos Directivo con extends y super, y finalmente mostraremos ambos objetos. La salida debe confirmar que la información común se inicializa una sola vez y que la clase hija aporta su responsabilidad propia.

**Problema concreto.** Si duplicamos nombre y sueldo en cada clase, modificar las reglas comunes obliga a corregir múltiples archivos y aumenta la posibilidad de inconsistencias.

**Archivos y punto de partida.** Proyecto independiente `EJ01`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Superclase

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** protected habilita acceso de las subclases, sin hacer público el dato a cualquier consumidor; this.nombre distingue atributo de parámetro. El constructor establece un objeto válido antes de usarlo.

**Escribe ahora, literalmente:**
```java
class Empleado {
    protected String nombre;
    protected double sueldo;
    Empleado(String nombre, double sueldo) {
        this.nombre = nombre;
        this.sueldo = sueldo;
    }
    String ficha() { return nombre + " | S/ " + sueldo; }
}
```

**Estado después:** `Superclase` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Subclase

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** extends expresa que Directivo ES UN Empleado. super(nombre, sueldo) llama al constructor padre y debe ejecutarse primero. area es exclusivo de la subclase, por eso no se introduce artificialmente en Empleado.

**Escribe ahora, literalmente:**
```java
class Directivo extends Empleado {
    private String area;
    Directivo(String nombre, double sueldo, String area) {
        super(nombre, sueldo);
        this.area = area;
    }
    String area() { return area; }
}
```

**Estado después:** `Subclase` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Punto de entrada

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** new crea las instancias. d.ficha() se hereda: no duplicamos ese método. Se imprime también area() para comprobar la especialización.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Empleado e = new Empleado("Ana", 1800);
        Directivo d = new Directivo("Luis", 3600, "TI");
        System.out.println(e.ficha());
        System.out.println(d.ficha() + " | " + d.area());
    }
}
```

**Estado después:** `Punto de entrada` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Superclase | protected habilita acceso de las subclases, sin hacer público el dato a cualquier consumidor; this. | Mantiene una responsabilidad local y verificable. |

| Subclase | extends expresa que Directivo ES UN Empleado. | Mantiene una responsabilidad local y verificable. |

| Punto de entrada | new crea las instancias. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ01

```java
class Empleado {
    protected String nombre;
    protected double sueldo;
    Empleado(String nombre, double sueldo) {
        this.nombre = nombre;
        this.sueldo = sueldo;
    }
    String ficha() { return nombre + " | S/ " + sueldo; }
}

class Directivo extends Empleado {
    private String area;
    Directivo(String nombre, double sueldo, String area) {
        super(nombre, sueldo);
        this.area = area;
    }
    String area() { return area; }
}

public class Main {
    public static void main(String[] args) {
        Empleado e = new Empleado("Ana", 1800);
        Directivo d = new Directivo("Luis", 3600, "TI");
        System.out.println(e.ficha());
        System.out.println(d.ficha() + " | " + d.area());
    }
}
```

## Predicción antes de ejecutar
Si eliminamos super(nombre, sueldo), ¿qué ocurrirá?

## Ejecuta y valida
Dentro del directorio `EJ01/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Ana | S/ 1800.0
Luis | S/ 3600.0 | TI
```

**Interpretación:** No compilará: Empleado no tiene constructor sin parámetros y Java intenta invocarlo implícitamente.

**Variación:** Crear un segundo directivo del área Ventas; comprobar que usa la misma ficha().

**Error controlado:** Eliminar temporalmente super(nombre, sueldo) provoca un error de constructor.

**Corrección razonada:** Restituir super(nombre, sueldo) como primera instrucción del constructor hijo.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T01 — Tarea espejo de EJ01

**Enunciado:** Agregar la clase Analista extends Empleado con el atributo lenguaje y mostrar la ficha de Rosa, sueldo 2400, Java.

**Archivo:** proyecto independiente `T01/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** Copiar el patrón estructural de Directivo, pero agregar lenguaje en vez de area.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Rosa | S/ 2400.0 | Java
```


---
# EJ02 — Especializar un cálculo mediante @Override

**Objetivo técnico.** Cuando todas las personas reciben un pago, algunas responsabilidades necesitan reglas distintas. Partiremos de la clase Empleado con pagoBase(); Directivo sobrescribirá calcularPago() para añadir una bonificación fija y delegará el cálculo común a super.calcularPago(). La impresión de ambos pagos demostrará la sobrescritura sin duplicar la fórmula del padre.

**Problema concreto.** Si un directivo necesita una bonificación, editar la lógica para todos los empleados produciría pagos incorrectos.

**Archivos y punto de partida.** Proyecto independiente `EJ02`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Regla común

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** calcularPago() encapsula el contrato mínimo: un empleado recibe su sueldo. El constructor conserva ese estado para ser reutilizado por especializaciones.

**Escribe ahora, literalmente:**
```java
class Empleado {
    protected double sueldo;
    Empleado(double sueldo) { this.sueldo = sueldo; }
    double calcularPago() { return sueldo; }
}
```

**Estado después:** `Regla común` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Redefinición

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** @Override obliga al compilador a comprobar la firma heredada. super.calcularPago() ejecuta la versión de Empleado; después sumamos únicamente el bono de Directivo. Sin super, deberíamos repetir la fórmula.

**Escribe ahora, literalmente:**
```java
class Directivo extends Empleado {
    private double bono;
    Directivo(double sueldo, double bono) {
        super(sueldo);
        this.bono = bono;
    }
    @Override
    double calcularPago() { return super.calcularPago() + bono; }
}
```

**Estado después:** `Redefinición` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Prueba

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** La misma llamada calcularPago() selecciona la implementación apropiada para cada instancia; el comportamiento distinto es visible sin modificar la superclase.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Empleado e = new Empleado(1800);
        Directivo d = new Directivo(3000, 500);
        System.out.println("Empleado: " + e.calcularPago());
        System.out.println("Directivo: " + d.calcularPago());
    }
}
```

**Estado después:** `Prueba` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Regla común | calcularPago() encapsula el contrato mínimo: un empleado recibe su sueldo. | Mantiene una responsabilidad local y verificable. |

| Redefinición | @Override obliga al compilador a comprobar la firma heredada. | Mantiene una responsabilidad local y verificable. |

| Prueba | La misma llamada calcularPago() selecciona la implementación apropiada para cada instancia; el comportamiento distinto es visible sin modificar la superclase. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ02

```java
class Empleado {
    protected double sueldo;
    Empleado(double sueldo) { this.sueldo = sueldo; }
    double calcularPago() { return sueldo; }
}

class Directivo extends Empleado {
    private double bono;
    Directivo(double sueldo, double bono) {
        super(sueldo);
        this.bono = bono;
    }
    @Override
    double calcularPago() { return super.calcularPago() + bono; }
}

public class Main {
    public static void main(String[] args) {
        Empleado e = new Empleado(1800);
        Directivo d = new Directivo(3000, 500);
        System.out.println("Empleado: " + e.calcularPago());
        System.out.println("Directivo: " + d.calcularPago());
    }
}
```

## Predicción antes de ejecutar
¿Qué resultado dará d.calcularPago() si el bono cambia a 700?

## Ejecuta y valida
Dentro del directorio `EJ02/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Empleado: 1800.0
Directivo: 3500.0
```

**Interpretación:** 3700.0; el cálculo heredado no cambia.

**Variación:** Probar bono cero para comprobar que un método sobrescrito puede delegar sin alterar el resultado.

**Error controlado:** Cambiar la firma a calcularPagos() y mantener @Override provoca error: no sobrescribe ningún método.

**Corrección razonada:** Recuperar exactamente calcularPago() sin parámetros y con retorno double.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T02 — Tarea espejo de EJ02

**Enunciado:** Crear Vendedor extends Empleado cuyo pago sea sueldo más comisión; sueldo 1500 y comisión 300.

**Archivo:** proyecto independiente `T02/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** Utilizar @Override y super.calcularPago(), evitando duplicar la lectura de sueldo.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Vendedor: 1800.0
```


---
# EJ03 — Crear un contrato abstracto para figuras

**Objetivo técnico.** Una plataforma debe calcular áreas de figuras con fórmulas diferentes, sin permitir que se cree una Figura genérica incompleta. Primero declararemos la clase abstracta Figura y su operación abstracta area(); después implementaremos Cuadrado y TrianguloEquilatero. La salida verificará dos resultados y mostrará por qué cada subclase es responsable de su fórmula.

**Problema concreto.** Una Figura sin forma concreta no tiene dimensiones ni fórmula suficiente para calcular un área.

**Archivos y punto de partida.** Proyecto independiente `EJ03`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Contrato abstracto

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** abstract class impide new Figura(). El método abstract area() no tiene cuerpo, porque una fórmula única no representa correctamente todas las formas.

**Escribe ahora, literalmente:**
```java
abstract class Figura {
    abstract double area();
}
```

**Estado después:** `Contrato abstracto` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Cuadrado

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Cuadrado proporciona lado y la implementación concreta lado*lado, cumpliendo la obligación del contrato abstracto.

**Escribe ahora, literalmente:**
```java
class Cuadrado extends Figura {
    private double lado;
    Cuadrado(double lado) { this.lado = lado; }
    @Override
    double area() { return lado * lado; }
}
```

**Estado después:** `Cuadrado` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Triángulo

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Math.sqrt(3) obtiene la raíz de tres para la fórmula del triángulo equilátero; dividir entre cuatro es parte de esa fórmula. El nombre area() permanece idéntico.

**Escribe ahora, literalmente:**
```java
class TrianguloEquilatero extends Figura {
    private double lado;
    TrianguloEquilatero(double lado) { this.lado = lado; }
    @Override
    double area() { return Math.sqrt(3) * lado * lado / 4; }
}
```

**Estado después:** `Triángulo` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 4 — Comprobación

**Estado antes:** existen 3 bloques completos anteriores; ahora se introduce el bloque 4 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** printf %.2f redondea solo la visualización a dos decimales, no cambia el double calculado.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        System.out.printf("Cuadrado: %.2f%n", new Cuadrado(4).area());
        System.out.printf("Triangulo: %.2f%n", new TrianguloEquilatero(2).area());
    }
}
```

**Estado después:** `Comprobación` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Contrato abstracto | abstract class impide new Figura(). | Mantiene una responsabilidad local y verificable. |

| Cuadrado | Cuadrado proporciona lado y la implementación concreta lado*lado, cumpliendo la obligación del contrato abstracto. | Mantiene una responsabilidad local y verificable. |

| Triángulo | Math. | Mantiene una responsabilidad local y verificable. |

| Comprobación | printf %. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ03

```java
abstract class Figura {
    abstract double area();
}

class Cuadrado extends Figura {
    private double lado;
    Cuadrado(double lado) { this.lado = lado; }
    @Override
    double area() { return lado * lado; }
}

class TrianguloEquilatero extends Figura {
    private double lado;
    TrianguloEquilatero(double lado) { this.lado = lado; }
    @Override
    double area() { return Math.sqrt(3) * lado * lado / 4; }
}

public class Main {
    public static void main(String[] args) {
        System.out.printf("Cuadrado: %.2f%n", new Cuadrado(4).area());
        System.out.printf("Triangulo: %.2f%n", new TrianguloEquilatero(2).area());
    }
}
```

## Predicción antes de ejecutar
¿Por qué new Figura() no sería válido?

## Ejecuta y valida
Dentro del directorio `EJ03/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Cuadrado: 16.00
Triangulo: 1.73
```

**Interpretación:** Figura es abstracta; requiere una subclase concreta que implemente area().

**Variación:** Duplicar lado del cuadrado para observar crecimiento cuadrático del área.

**Error controlado:** Quitar area() de Cuadrado sin declarar Cuadrado abstract provoca error de compilación.

**Corrección razonada:** Restaurar @Override double area() { return lado * lado; }.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T03 — Tarea espejo de EJ03

**Enunciado:** Crear Rectangulo extends Figura con base=3 y altura=5; imprimir área 15.00.

**Archivo:** proyecto independiente `T03/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** El contrato area() se mantiene, pero requiere dos atributos en el constructor.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Rectangulo: 15.00
```


---
# EJ04 — Usar referencias de la superclase y polimorfismo

**Objetivo técnico.** Una lista de figuras debe calcular resultados sin preguntar por el tipo de cada objeto. Definiremos Figura como clase abstracta, crearemos dos implementaciones y guardaremos ambas en un arreglo Figura[]. El ciclo invocará area() y Java resolverá qué implementación corresponde en tiempo de ejecución.

**Problema concreto.** Si el consumidor tuviera que preguntar por cada figura con if, cada nueva figura obligaría a alterar el recorrido.

**Archivos y punto de partida.** Proyecto independiente `EJ04`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Jerarquía

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** El tipo Figura sirve como contrato común; cada objeto concreto realiza su fórmula. Esto reutiliza la abstracción construida anteriormente sin introducir lógica específica dentro de Figura.

**Escribe ahora, literalmente:**
```java
abstract class Figura { abstract double area(); }
class Cuadrado extends Figura {
    private double lado;
    Cuadrado(double lado) { this.lado = lado; }
    @Override double area() { return lado * lado; }
}
class Rectangulo extends Figura {
    private double base, altura;
    Rectangulo(double base, double altura) { this.base = base; this.altura = altura; }
    @Override double area() { return base * altura; }
}
```

**Estado después:** `Jerarquía` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Recorrido polimórfico

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** El arreglo almacena referencias a ambos objetos porque ambos son Figura. En cada vuelta, figura apunta a un objeto concreto y figura.area() usa sobrescritura dinámica; no es necesario instanceof ni convertir tipos.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Figura[] figuras = { new Cuadrado(2), new Rectangulo(3, 5) };
        for (Figura figura : figuras) {
            System.out.printf("Area: %.2f%n", figura.area());
        }
    }
}
```

**Estado después:** `Recorrido polimórfico` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Jerarquía | El tipo Figura sirve como contrato común; cada objeto concreto realiza su fórmula. | Mantiene una responsabilidad local y verificable. |

| Recorrido polimórfico | El arreglo almacena referencias a ambos objetos porque ambos son Figura. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ04

```java
abstract class Figura { abstract double area(); }
class Cuadrado extends Figura {
    private double lado;
    Cuadrado(double lado) { this.lado = lado; }
    @Override double area() { return lado * lado; }
}
class Rectangulo extends Figura {
    private double base, altura;
    Rectangulo(double base, double altura) { this.base = base; this.altura = altura; }
    @Override double area() { return base * altura; }
}

public class Main {
    public static void main(String[] args) {
        Figura[] figuras = { new Cuadrado(2), new Rectangulo(3, 5) };
        for (Figura figura : figuras) {
            System.out.printf("Area: %.2f%n", figura.area());
        }
    }
}
```

## Predicción antes de ejecutar
Si invertimos el orden de los objetos, ¿se modifica la fórmula?

## Ejecuta y valida
Dentro del directorio `EJ04/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Area: 4.00
Area: 15.00
```

**Interpretación:** No. Cambia el orden de las líneas, no el método que ejecuta cada instancia.

**Variación:** Agregar un tercer Cuadrado(5), sin cambiar el for.

**Error controlado:** Intentar figura.lado en el bucle falla: el tipo de referencia Figura no declara ese atributo.

**Corrección razonada:** Invocar únicamente el contrato común area(); los detalles permanecen encapsulados.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T04 — Tarea espejo de EJ04

**Enunciado:** Crear un arreglo Figura[] con Rectangulo(2,4) y Cuadrado(3) y mostrar áreas 8.00 y 9.00.

**Archivo:** proyecto independiente `T04/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** El bucle no debe tener condicionales por tipo; reutilizar el despacho dinámico.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Area: 8.00
Area: 9.00
```


---
# EJ05 — Implementar una capacidad con interface

**Objetivo técnico.** Un ave y un dron pueden volar, pero no comparten una relación natural de herencia de clases. Definiremos la interfaz Volador con despegar(), luego implementaremos su contrato en Ave y Dron. Un arreglo Volador[] mostrará que un mismo consumidor puede trabajar con tipos distintos mediante una capacidad compartida.

**Problema concreto.** Hacer que Ave herede de Dron sería una jerarquía incorrecta. Necesitamos describir lo que pueden hacer, no qué son.

**Archivos y punto de partida.** Proyecto independiente `EJ05`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Contrato de capacidad

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** interface declara el método común sin decidir la implementación de cada aparato. Los métodos abstractos de interfaz son public de manera implícita.

**Escribe ahora, literalmente:**
```java
interface Volador {
    String despegar();
}
```

**Estado después:** `Contrato de capacidad` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Dos implementaciones

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** implements obliga a proporcionar el método con visibilidad public; Ave y Dron resuelven despegar() de forma diferente, sin pertenecer a una misma superclase.

**Escribe ahora, literalmente:**
```java
class Ave implements Volador {
    @Override public String despegar() { return "Ave: bate las alas"; }
}
class Dron implements Volador {
    @Override public String despegar() { return "Dron: activa motores"; }
}
```

**Estado después:** `Dos implementaciones` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Uso por contrato

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Volador[] guarda referencias a objetos con esa capacidad. Cada invocación selecciona la implementación concreta, lo que favorece el desacoplamiento.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Volador[] flota = {new Ave(), new Dron()};
        for (Volador v : flota) System.out.println(v.despegar());
    }
}
```

**Estado después:** `Uso por contrato` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Contrato de capacidad | interface declara el método común sin decidir la implementación de cada aparato. | Mantiene una responsabilidad local y verificable. |

| Dos implementaciones | implements obliga a proporcionar el método con visibilidad public; Ave y Dron resuelven despegar() de forma diferente, sin pertenecer a una misma superclase. | Mantiene una responsabilidad local y verificable. |

| Uso por contrato | Volador[] guarda referencias a objetos con esa capacidad. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ05

```java
interface Volador {
    String despegar();
}

class Ave implements Volador {
    @Override public String despegar() { return "Ave: bate las alas"; }
}
class Dron implements Volador {
    @Override public String despegar() { return "Dron: activa motores"; }
}

public class Main {
    public static void main(String[] args) {
        Volador[] flota = {new Ave(), new Dron()};
        for (Volador v : flota) System.out.println(v.despegar());
    }
}
```

## Predicción antes de ejecutar
¿Puede Dron implementar despegar() con visibilidad package-private?

## Ejecuta y valida
Dentro del directorio `EJ05/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Ave: bate las alas
Dron: activa motores
```

**Interpretación:** No: al implementar un método público de interfaz no se puede reducir su visibilidad.

**Variación:** Cambiar el mensaje de Dron, sin modificar Volador ni el ciclo.

**Error controlado:** Omitir public en el método sobrescrito da un error por reducción de visibilidad.

**Corrección razonada:** Definir @Override public String despegar().

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T05 — Tarea espejo de EJ05

**Enunciado:** Crear Helicoptero implements Volador y una prueba que muestre "Helicoptero: gira rotor".

**Archivo:** proyecto independiente `T05/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** Usar exactamente la firma String despegar() y visibilidad public.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Helicoptero: gira rotor
```


---
# EJ06 — Combinar interfaces sin herencia múltiple de clases

**Objetivo técnico.** Un dron de inspección puede volar y también registrar una observación. Crearemos dos interfaces independientes, Volador y Registrable, que Dron implementará simultáneamente. El ejemplo probará las dos capacidades sobre el mismo objeto, sin inventar una segunda superclase ni duplicar un árbol de herencia.

**Problema concreto.** Java no permite que una clase extienda dos superclases. Las capacidades combinables se expresan mediante interfaces.

**Archivos y punto de partida.** Proyecto independiente `EJ06`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Contratos independientes

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Volador define la capacidad de desplazamiento y Registrable la capacidad de registrar evidencia, sin imponer parentesco entre clases.

**Escribe ahora, literalmente:**
```java
interface Volador { String despegar(); }
interface Registrable { String registrar(String dato); }
```

**Estado después:** `Contratos independientes` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Implementación combinada

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** La lista separada por comas en implements obliga a Dron a cumplir ambos contratos. @Override documenta que cada método satisface una firma declarada.

**Escribe ahora, literalmente:**
```java
class Dron implements Volador, Registrable {
    @Override public String despegar() { return "Dron en vuelo"; }
    @Override public String registrar(String dato) { return "Registro: " + dato; }
}
```

**Estado después:** `Implementación combinada` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Prueba de contratos

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** El objeto dron se usa como Volador para despegar y como Registrable para registrar; las referencias muestran dos vistas del mismo objeto.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Dron dron = new Dron();
        Volador v = dron;
        Registrable r = dron;
        System.out.println(v.despegar());
        System.out.println(r.registrar("Puente revisado"));
    }
}
```

**Estado después:** `Prueba de contratos` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Contratos independientes | Volador define la capacidad de desplazamiento y Registrable la capacidad de registrar evidencia, sin imponer parentesco entre clases. | Mantiene una responsabilidad local y verificable. |

| Implementación combinada | La lista separada por comas en implements obliga a Dron a cumplir ambos contratos. | Mantiene una responsabilidad local y verificable. |

| Prueba de contratos | El objeto dron se usa como Volador para despegar y como Registrable para registrar; las referencias muestran dos vistas del mismo objeto. | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ06

```java
interface Volador { String despegar(); }
interface Registrable { String registrar(String dato); }

class Dron implements Volador, Registrable {
    @Override public String despegar() { return "Dron en vuelo"; }
    @Override public String registrar(String dato) { return "Registro: " + dato; }
}

public class Main {
    public static void main(String[] args) {
        Dron dron = new Dron();
        Volador v = dron;
        Registrable r = dron;
        System.out.println(v.despegar());
        System.out.println(r.registrar("Puente revisado"));
    }
}
```

## Predicción antes de ejecutar
¿Qué método puede invocarse con la referencia v?

## Ejecuta y valida
Dentro del directorio `EJ06/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Dron en vuelo
Registro: Puente revisado
```

**Interpretación:** Solo despegar(), porque su tipo declarado es Volador.

**Variación:** Crear una segunda variable Registrable para anotar otra inspección.

**Error controlado:** Intentar v.registrar("x") falla en compilación aunque el objeto real sea un Dron.

**Corrección razonada:** Usar la referencia de interfaz Registrable r o una referencia de tipo Dron.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T06 — Tarea espejo de EJ06

**Enunciado:** Construir RobotInspeccion que implemente Operable y Registrable; salida Operativo y Registro: OK.

**Archivo:** proyecto independiente `T06/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** Dos contratos independientes, dos implementaciones públicas y un objeto compartido.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Operativo
Registro: OK
```


---
# EJ07 — Integrar herencia, abstracción, interfaces y sobrescritura

**Objetivo técnico.** Un sistema de planillas necesita representar trabajadores comunes y directivos, impedir empleados incompletos y calcular bonificaciones aplicables solo a ciertos perfiles. Diseñaremos Empleado como clase abstracta con pago(), Directivo como subclase e Incentivable como interfaz. Probaremos un arreglo de empleados y después consultaremos el incentivo a través de su contrato.

**Problema concreto.** Si cada módulo calcula el pago con if por tipo y duplica reglas, el sistema se vuelve difícil de extender y probar.

**Archivos y punto de partida.** Proyecto independiente `EJ07`, archivo `src/Main.java` vacío, clase pública `Main` situada al final. No crear paquete Java.

**Secuencia de construcción guiada:**

## Paso 1 — Abstracción principal e interfaz

**Estado antes:** existen 0 bloques completos anteriores; ahora se introduce el bloque 1 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Empleado abstracta conserva nombre y obliga a cualquier perfil concreto a definir pago(). Incentivable declara una capacidad independiente del parentesco.

**Escribe ahora, literalmente:**
```java
abstract class Empleado {
    protected String nombre;
    Empleado(String nombre) { this.nombre = nombre; }
    abstract double pago();
}
interface Incentivable { double incentivo(); }
```

**Estado después:** `Abstracción principal e interfaz` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 2 — Especializaciones

**Estado antes:** existen 1 bloques completos anteriores; ahora se introduce el bloque 2 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** Administrativo entrega sueldo sin bono; Directivo hereda el nombre, satisface Incentivable e implementa pago() mediante sueldo + incentivo(). La firma pública de incentivo() cumple el contrato.

**Escribe ahora, literalmente:**
```java
class Administrativo extends Empleado {
    private double sueldo;
    Administrativo(String nombre, double sueldo) {
        super(nombre); this.sueldo = sueldo;
    }
    @Override double pago() { return sueldo; }
}
class Directivo extends Empleado implements Incentivable {
    private double sueldo, bono;
    Directivo(String nombre, double sueldo, double bono) {
        super(nombre); this.sueldo = sueldo; this.bono = bono;
    }
    @Override public double incentivo() { return bono; }
    @Override double pago() { return sueldo + incentivo(); }
}
```

**Estado después:** `Especializaciones` está declarado. Todavía faltan bloques para completar el ejercicio; no ejecutes aún.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Paso 3 — Uso integrado

**Estado antes:** existen 2 bloques completos anteriores; ahora se introduce el bloque 3 en `Main.java`, después del último bloque escrito.

**Por qué lo necesitamos:** El arreglo Empleado[] activa el despacho dinámico de pago(). Una referencia Incentivable puede invocar incentivo() pero no nombre o pago(), mostrando desacoplamiento y límites del tipo declarado.

**Escribe ahora, literalmente:**
```java
public class Main {
    public static void main(String[] args) {
        Empleado[] equipo = {
            new Administrativo("Ana", 1800),
            new Directivo("Luis", 3000, 500)
        };
        for (Empleado e : equipo) {
            System.out.println(e.nombre + ": " + e.pago());
        }
        Incentivable perfil = new Directivo("Rosa", 2500, 400);
        System.out.println("Incentivo Rosa: " + perfil.incentivo());
    }
}
```

**Estado después:** `Uso integrado` está declarado. Ya puede ejecutarse el programa completo.

**Verifica la decisión:** identifica qué firma, relación o atributo introdujiste y justifica por qué está ubicado en esa clase.

## Auditoría del archivo

| Elemento | Qué hace | Por qué existe |

|---|---|---|

| Abstracción principal e interfaz | Empleado abstracta conserva nombre y obliga a cualquier perfil concreto a definir pago(). | Mantiene una responsabilidad local y verificable. |

| Especializaciones | Administrativo entrega sueldo sin bono; Directivo hereda el nombre, satisface Incentivable e implementa pago() mediante sueldo + incentivo(). | Mantiene una responsabilidad local y verificable. |

| Uso integrado | El arreglo Empleado[] activa el despacho dinámico de pago(). | Mantiene una responsabilidad local y verificable. |

## Archivo completo al terminar EJ07

```java
abstract class Empleado {
    protected String nombre;
    Empleado(String nombre) { this.nombre = nombre; }
    abstract double pago();
}
interface Incentivable { double incentivo(); }

class Administrativo extends Empleado {
    private double sueldo;
    Administrativo(String nombre, double sueldo) {
        super(nombre); this.sueldo = sueldo;
    }
    @Override double pago() { return sueldo; }
}
class Directivo extends Empleado implements Incentivable {
    private double sueldo, bono;
    Directivo(String nombre, double sueldo, double bono) {
        super(nombre); this.sueldo = sueldo; this.bono = bono;
    }
    @Override public double incentivo() { return bono; }
    @Override double pago() { return sueldo + incentivo(); }
}

public class Main {
    public static void main(String[] args) {
        Empleado[] equipo = {
            new Administrativo("Ana", 1800),
            new Directivo("Luis", 3000, 500)
        };
        for (Empleado e : equipo) {
            System.out.println(e.nombre + ": " + e.pago());
        }
        Incentivable perfil = new Directivo("Rosa", 2500, 400);
        System.out.println("Incentivo Rosa: " + perfil.incentivo());
    }
}
```

## Predicción antes de ejecutar
¿Se puede crear new Empleado("X")? ¿Por qué?

## Ejecuta y valida
Dentro del directorio `EJ07/src`, ejecuta `javac -encoding UTF-8 Main.java` y después `java Main` (o Run en IntelliJ).

**Resultado esperado:**
```text
Ana: 1800.0
Luis: 3500.0
Incentivo Rosa: 400.0
```

**Interpretación:** No: la clase es abstracta y exige una implementación concreta de pago().

**Variación:** Cambiar bono de Luis a 800; la primera salida se mantiene y Luis pasa a 3800.

**Error controlado:** Omitir pago() en Directivo deja métodos abstractos sin implementar en una clase concreta.

**Corrección razonada:** Restituir @Override double pago() y mantener el contrato de Incentivable.

## Qué debes poder explicar
Compara el comportamiento de este ejemplo con el anterior e identifica exactamente el efecto de `extends`, `abstract`, `implements`, `@Override` o `super` que aparezca en el código.

## T07 — Tarea espejo de EJ07

**Enunciado:** Agregar Tecnico extends Empleado con pago base 2200; añadir un Directivo de 2000 y bono 200, e imprimir pagos de ambos.

**Archivo:** proyecto independiente `T07/src/Main.java`. **Restricción:** no incluir dependencias externas; sigue el patrón del ejemplo y construye tus propias clases. **Pista:** Evitar instanceof: recorrer como Empleado[] para invocar pago() en cada instancia.

**Evidencia a entregar:** código fuente y captura de la salida; además escribe dos frases justificando la decisión técnica.

**Criterio de validación:** la salida exacta debe ser:
```text
Mario: 2200.0
Eva: 2200.0
```


---
## Cierre de sesión

Al completar esta sesión hemos comprobado que la herencia no consiste solo en añadir extends, sino en reconocer una relación correcta entre tipos. Nuestro Empleado centraliza la información compartida y Directivo especializa responsabilidades sin copiar los mismos campos. Con @Override hemos observado cómo una subclase puede conservar el contrato de un método y cambiar su comportamiento, y con super hemos recuperado de forma explícita una operación definida en la superclase. Después cambiamos de escenario: Figura representa una categoría cuyo cálculo depende de la forma concreta, por lo que convertirla en clase abstracta expresa una regla del dominio en lugar de permitir objetos incompletos. En los arreglos de Figura comprobamos que una referencia general puede activar métodos diferentes según el objeto real. Finalmente, Volador e Incentivable mostraron que una interfaz describe una capacidad implementable por clases que no necesitan pertenecer a la misma rama de herencia. Cuando encontraste un error de constructor, una visibilidad incorrecta o un método abstracto pendiente, la reparación dependió de leer el contrato de la clase y no de borrar código al azar. Repasa la diferencia entre heredar estado y cumplir una interfaz; vuelve a ejecutar las variaciones y verifica qué cambia y qué permanece estable. En la próxima sesión podrás aplicar estos criterios de diseño a modelos más grandes, defendiendo la ubicación de cada responsabilidad. Sigue reforzando el aprendizaje en Lideratec Academy: https://lideratecacademy.com/blog/ y https://www.youtube.com/@LideratecAcademy.