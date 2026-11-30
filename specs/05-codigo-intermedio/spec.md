# Spec — Generación de código intermedio de RG

**Depende de:** `specs/01-diseno/spec.md` · `specs/02-tabla-simbolos/spec.md` · `specs/04-analizador-sintactico/spec.md`
**Entrada:** el programa reconocido por el parser.
**Salida:** una lista de tercetos en `out/tercetos.txt`.

## Objetivo

Representar las operaciones y el orden de ejecución del programa en una lista de tercetos. Cada terceto indica una acción que las etapas posteriores traducirán a assembler. En esta etapa no se ejecutan las operaciones ni se genera assembler.

## Estructuras que se usan

- **Lista de tercetos.** Se agregan al final y el número de orden es su identificador.
- **Referencias a operandos.** `TS:x` es una entrada de la tabla de símbolos —variable, constante o cadena—. `TER:3` es el resultado que dejó el terceto 3. `DIR:8` es un destino de salto o la entrada de una función.
- **Saltos sin completar.** Un salto se agrega con el destino vacío y se completa más tarde, cuando se conoce el número del terceto de destino.
- **Listas de saltos de una condición.** Toda condición lleva dos: los saltos que se toman cuando resulta falsa y los que se toman cuando resulta verdadera.
- **Pila de if.** Guarda las condiciones sin completar de los `if` abiertos.
- **Pila de loop.** Guarda el número del terceto donde empieza el cuerpo de cada ciclo.

## Cómo se va armando la lista

El parser reconoce el programa usando las reglas de la gramática. Cada vez que reconoce una parte que requiere una acción, ejecuta la acción asociada y agrega el terceto correspondiente al final de la lista.

La lista se arma en el orden en que se reconocen las operaciones. Si una operación usa el resultado de otra, guarda como operando el número del terceto que produjo ese resultado.

Por ejemplo, para `c = a + b * d;` la multiplicación se representa primero por tener mayor precedencia:

    3  MUL   TS:b   TS:d
    4  SUMA  TS:a   TER:3
    5  ASIG  TS:c   TER:4

Los índices concretos dependen de los tercetos que ya se hayan agregado, incluido el salto inicial.

## Qué hace cada acción

Cada acción indica la regla que la dispara, el momento en que se ejecuta, los pasos y el terceto que queda escrito.

### Inicio del programa

**Regla:** `entrada : vacío`, antes de leer la primera función.

Se agrega un salto incondicional con el destino sin completar y se guarda su número.

**Queda:** `0  BI  -  -`

### Encabezado de una función

**Regla:** `definicion_funcion : ID ( ID ) cuerpo`, antes del cuerpo.

1. Se marca el parámetro como declarado.
2. La función pasa a ser la función actual.
3. Se crea en la tabla de símbolos la celda del valor de retorno, `@ret_<nombre>`.
4. Se anota que el código de la función empieza en el terceto que viene.
5. Si hay llamadas pendientes a esta función, se completan con el parámetro, el terceto de entrada y la celda de retorno.

**No agrega terceto.**

### Encabezado de main

**Regla:** `funcion_main : MAIN ( ) cuerpo`, antes del cuerpo.

`main` pasa a ser la función actual y se completa el destino del salto inicial con el número del terceto que viene.

**Queda:** en un programa cuya función ocupa los tercetos 1 a 3, el terceto cero pasa a ser `0  BI  DIR:4  -`

### Declaración

**Regla:** `declaracion : VAR ID ;`

Si la variable ya estaba declarada se informa E7. Si no, se la marca como declarada.

**No agrega terceto.**

### Identificador, constante o expresión entre paréntesis

**Reglas:** `factor : ID`, `factor : CTE`, `factor : ( expresion )`

Si es un identificador y no está declarado se informa E6. Se devuelve la referencia a su entrada en la tabla de símbolos. Los paréntesis devuelven lo mismo que la expresión interior.

**No agregan terceto.** Devuelven `TS:a`, `TS:2/3` o lo que haya devuelto la expresión.

### Suma, resta, multiplicación y división

**Reglas:** `expresion : expresion OP_SUMA termino` y `OP_RESTA`; `termino : termino OP_MUL factor` y `OP_DIV`

1. Se agrega un terceto con el operador y las referencias a los dos operandos, indicando que el resultado es racional.
2. Se devuelve una referencia al número de ese terceto.

**Queda:** para `a * b`, `3  MUL  TS:a  TS:b`, y la expresión que lo contiene recibe `TER:3`.

### Asignación

**Regla:** `asignacion : ID OP_ASIG expresion ;`

1. Se verifica que la variable esté declarada.
2. Se agrega un terceto de asignación con la variable como destino y el resultado de la expresión como origen.

**Queda:** para `a = 2/3;`, `1  ASIG  TS:a  TS:2/3`. Para `c = a * b;`, `4  ASIG  TS:c  TER:3`.

### Llamada a función

**Regla:** `invocacion : ID ( expresion )`

1. Se crea un temporal nuevo en la tabla de símbolos.
2. Si el nombre llamado coincide con la función actual, se informa E9.
3. Se agrega un terceto que copia el argumento al parámetro de la función.
4. Se agrega el terceto de llamada, apuntando al primer terceto de la función.
5. Se agrega un terceto que copia la celda de retorno al temporal.
6. Se devuelve el temporal.

**Queda:** para `cuadrado(3/2)`, con `cuadrado` empezando en el terceto 1:

    4  ASIG  TS:x       TS:3/2
    5  CALL  DIR:1      -
    6  ASIG  TS:@tmp0   TS:@ret_cuadrado

y la expresión que contiene la llamada recibe `TS:@tmp0`.

Si la función todavía no fue definida, los tres tercetos se agregan con los datos faltantes sin completar y la llamada se anota como pendiente.

### Return

**Regla:** `retorno : RETURN expresion ;`

1. Se agrega un terceto que copia la expresión a la celda de retorno de la función actual.
2. Se agrega el terceto de retorno, sin operandos.

**Queda:** para `return x * x;` dentro de `cuadrado`:

    1  MUL   TS:x              TS:x
    2  ASIG  TS:@ret_cuadrado  TER:1
    3  RET   -                 -

### Write

**Reglas:** `salida : WRITE ( expresion ) ;` y `salida : WRITE ( CADENA ) ;`

Con una expresión se agrega un terceto de salida con su resultado. Con un texto entre comillas se agrega un terceto de salida de cadena.

**Queda:** `6  WRITE  TS:c  -` y `5  WRITE_STR  TS:Resultado  -`

### Comparación

**Regla:** `condicion : expresion op_comparacion expresion`

1. Se agrega un terceto con el operador de comparación y las dos expresiones. El resultado es un entero: −1 si la comparación se cumple, 0 si no.
2. Se agrega un salto por falso que mira ese resultado, con el destino sin completar.
3. Se devuelve la condición con ese salto anotado en su lista de saltos por falso.

**Queda:** para `a < b`

    3  MENOR  TS:a    TS:b
    4  BF     TER:3   -

### Unión de dos condiciones con and

**Regla:** `condiciones : condiciones op_logico condicion`, con `and`.

Entre las dos condiciones:

1. Se completan los saltos por verdadero de la izquierda con el número del terceto que viene.
2. Se vacía esa lista.

Al terminar la condición derecha se juntan los saltos por falso de ambas y se conservan como saltos por verdadero solo los de la derecha.

**Queda:** para `if ((a < b) and (a == 1/1))`, con el `else` empezando en el terceto 9, los dos saltos por falso apuntan al mismo destino:

    3  MENOR  TS:a    TS:b
    4  BF     TER:3   DIR:9
    5  IGUAL  TS:a    TS:1/1
    6  BF     TER:5   DIR:9

### Unión de dos condiciones con or

**Regla:** `condiciones : condiciones op_logico condicion`, con `or`.

Entre las dos condiciones:

1. Se agrega un salto incondicional con el destino sin completar y se lo anota en la lista de saltos por verdadero de la izquierda.
2. Se completan los saltos por falso de la izquierda con el número del terceto que viene.
3. Se vacía la lista de saltos por falso.

Al terminar la condición derecha se juntan los saltos por verdadero de ambas y se conservan como saltos por falso solo los de la derecha.

**Queda:** para `if ((a < 0/1) or (b <= 1/2))`, con el bloque empezando en el terceto 15 y el `else` en el 17:

    10  MENOR        TS:a     TS:0/1
    11  BF           TER:10   DIR:13
    12  BI           DIR:15   -
    13  MENOR_IGUAL  TS:b     TS:1/2
    14  BF           TER:13   DIR:17

### Cierre del paréntesis de la condición de un if

**Regla:** `seleccion : IF ( condiciones ) bloque fin_seleccion`, antes del bloque.

1. Se completan los saltos por verdadero con el número del terceto que viene.
2. Se vacía esa lista.
3. Se guarda la condición en la pila de if, con una marca que indica que no hay else.

**No agrega terceto.**

### Else

**Regla:** `fin_seleccion : ELSE bloque`, antes del bloque.

1. Se agrega un salto incondicional con el destino sin completar.
2. Se completan los saltos por falso con el número del terceto que viene.
3. Se vacía esa lista y se guarda el número del salto agregado.

**Queda:** `8  BI  -  -`, que se completa al cerrar el if.

### Fin del if

**Regla:** `fin_seleccion`, al reducir.

Se saca la condición de la pila de if:

- Si hubo else, se completa el salto guardado con el número del terceto que viene.
- Si no hubo else, se completan los saltos por falso con ese mismo número.

**Queda:** con el bloque del if en el terceto 7, el else en el 9 y el programa siguiendo en el 10, el salto del else pasa a ser `8  BI  DIR:10  -`

### Palabra loop

**Regla:** `iteracion : LOOP bloque UNTIL ( condiciones ) ;`, antes del bloque.

Se guarda en la pila de loop el número del terceto que viene.

**No agrega terceto.**

### Fin de un loop until

**Regla:** `iteracion`, al reducir.

1. Se completan los saltos por verdadero de la condición con el número del terceto que viene.
2. Se completan los saltos por falso con el número guardado al reconocer el `loop`.

**Queda:** con el cuerpo del ciclo empezando en el terceto 3:

    7  MAYOR  TS:n    TS:4/1
    8  BF     TER:7   DIR:3

### Fin del programa

**Regla:** `programa`, al reducir.

Se invoca una sola vez al generador de assembler.

## Controles semánticos

Mientras agrega los tercetos, esta etapa verifica que las variables utilizadas estén declaradas, que no se declaren dos veces y que una función no se llame directamente a sí misma. Informa los errores semánticos correspondientes y continúa construyendo la lista.

| Error | Condición | Dónde se detecta |
|---|---|---|
| E6 | Variable no declarada | Al usar un identificador en una expresión o como destino de una asignación |
| E7 | Variable redeclarada | Al reconocer una declaración |
| E9 | Recursión directa | Al reconocer una llamada cuyo nombre coincide con la función actual |

## Resultado y comprobación

Al terminar el análisis del programa, la lista se escribe en `out/tercetos.txt`, incluso si se detectaron errores semánticos. Los destinos de saltos y llamadas deben quedar completos cuando se conozca la parte correspondiente del programa.

- Las operaciones aparecen en el orden definido por la precedencia y los paréntesis.
- Las asignaciones, comparaciones, salidas y llamadas representan las acciones del fuente.
- Los saltos de `if`, `else`, `and`, `or` y `loop ... until` llevan al lugar correcto.
- Los errores de declaración y recursión directa se informan sin detener la construcción de la lista.
- Los casos de prueba de RG producen los tercetos esperados.