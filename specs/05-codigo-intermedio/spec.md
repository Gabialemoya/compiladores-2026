# Spec — Generación de código intermedio de RG

**Depende de:** `specs/01-diseno/spec.md` · `specs/02-tabla-simbolos/spec.md` · `specs/04-analizador-sintactico/spec.md`  
**Entrada:** el programa reconocido por el parser.  
**Salida:** una lista de tercetos en `out/tercetos.txt`.

## Objetivo

Representar las operaciones y el orden de ejecución del programa en una lista de tercetos. Cada terceto indica una acción que las etapas posteriores traducirán a assembler. En esta etapa no se ejecutan las operaciones ni se genera assembler.

## Cómo se va armando la lista

El parser reconoce el programa usando las reglas de la gramática. Cada vez que reconoce una parte que requiere una acción —por ejemplo, una suma, una asignación o una comparación— ejecuta la acción asociada y agrega el terceto correspondiente al final de la lista.

La lista se arma en el orden en que se reconocen las operaciones. Si una operación usa el resultado de otra, guarda como operando el número del terceto que produjo ese resultado. Así, cada resultado queda disponible para los tercetos que se agreguen después.

Por ejemplo, para `c = a + b * d;`, primero se representa la multiplicación porque tiene mayor precedencia. Después se representa la suma y, por último, la asignación:

| Orden | Terceto | Qué representa |
|---|---|---|
| 1 | `MUL b, d` | Multiplica `b` por `d`; el resultado queda en este terceto |
| 2 | `SUMA a, resultado del terceto 1` | Suma `a` al resultado anterior |
| 3 | `ASIG c, resultado del terceto 2` | Guarda el resultado final en `c` |

Los índices concretos dependen de los tercetos que ya se hayan agregado al programa, incluido el salto inicial.

## Qué hace cada acción

Las acciones se ejecutan cuando el parser termina de reconocer una regla. En las
estructuras de control hay además acciones intermedias, que se ejecutan a mitad de
la regla.

### Al empezar a leer el programa

Se agrega un salto incondicional con el destino sin completar y se guarda su
número. Es el terceto cero.

### Al reconocer el encabezado de una función

1. Se marca el parámetro como declarado.
2. La función pasa a ser la función actual.
3. Se crea en la tabla de símbolos la celda del valor de retorno.
4. Se anota que el código de la función empieza en el terceto que viene.
5. Si hay llamadas pendientes a esta función, se completan: se les indica el
   parámetro, el terceto de entrada y la celda de retorno.

### Al reconocer el encabezado de main

`main` pasa a ser la función actual y se completa el destino del salto inicial con
el número del terceto que viene.

### Al reconocer una declaración

Si la variable ya estaba declarada, se informa E7. Si no, se la marca como
declarada. No se agrega terceto.

### Al reconocer un identificador o una constante dentro de una expresión

Si es un identificador y no está declarado, se informa E6. Se devuelve la
referencia a su entrada en la tabla de símbolos. No se agrega terceto.

Una expresión entre paréntesis devuelve lo mismo que la expresión interior y
tampoco agrega terceto.

### Al reconocer una suma, resta, multiplicación o división

1. Se agrega un terceto con el operador y las referencias a los dos operandos,
   indicando que el resultado es racional.
2. Se devuelve una referencia al número de ese terceto.

### Al reconocer una asignación

1. Se verifica que la variable del lado izquierdo esté declarada.
2. Se agrega un terceto de asignación, con la variable como destino y el resultado
   de la expresión como origen.

### Al reconocer una llamada a función

1. Se crea un temporal nuevo en la tabla de símbolos.
2. Si el nombre llamado coincide con la función actual, se informa E9.
3. Se agrega un terceto que copia el argumento al parámetro de la función.
4. Se agrega el terceto de llamada, apuntando al primer terceto de la función.
5. Se agrega un terceto que copia la celda de retorno al temporal.
6. Se devuelve el temporal.

Si la función todavía no fue definida, los tres tercetos se agregan con los datos
faltantes sin completar y la llamada se anota como pendiente.

### Al reconocer un return

1. Se agrega un terceto que copia la expresión a la celda de retorno de la función
   actual.
2. Se agrega el terceto de retorno, sin operandos.

### Al reconocer un write

Con una expresión, se agrega un terceto de salida con su resultado. Con un texto
entre comillas, se agrega un terceto de salida de cadena con la referencia a la
cadena.

### Al reconocer una comparación

1. Se agrega un terceto con el operador de comparación y las dos expresiones. El
   resultado es un entero: −1 si la comparación se cumple, 0 si no.
2. Se agrega un salto por falso que mira ese resultado, con el destino sin
   completar.
3. Se devuelve la condición con ese salto anotado en su lista de saltos por falso.

Toda condición lleva dos listas de saltos sin completar: los que se toman cuando
resulta falsa y los que se toman cuando resulta verdadera.

### Al unir dos condiciones con and

Entre las dos condiciones:

1. Se completan los saltos por verdadero de la izquierda con el número del terceto
   que viene.
2. Se vacía esa lista.

Al terminar la condición derecha se combinan las dos: se juntan los saltos por
falso de ambas y se conservan como saltos por verdadero solo los de la derecha.

### Al unir dos condiciones con or

Entre las dos condiciones:

1. Se agrega un salto incondicional con el destino sin completar y se lo anota en
   la lista de saltos por verdadero de la izquierda.
2. Se completan los saltos por falso de la izquierda con el número del terceto que
   viene.
3. Se vacía la lista de saltos por falso.

Al terminar la condición derecha se combinan las dos: se juntan los saltos por
verdadero de ambas y se conservan como saltos por falso solo los de la derecha.

### Al cerrar el paréntesis de la condición de un if

1. Se completan los saltos por verdadero con el número del terceto que viene.
2. Se vacía esa lista.
3. Se guarda la condición en una pila, con una marca que indica que no hay else.

### Al reconocer el else

1. Se agrega un salto incondicional con el destino sin completar.
2. Se completan los saltos por falso con el número del terceto que viene.
3. Se vacía esa lista y se guarda el número del salto agregado.

### Al terminar el if

Se saca la condición de la pila:

- Si hubo else, se completa el salto guardado con el número del terceto que viene.
- Si no hubo else, se completan los saltos por falso con ese mismo número.

### Al reconocer la palabra loop

Acción intermedia, antes del cuerpo: se guarda en una pila el número del terceto
que viene.

### Al terminar un loop until

1. Se completan los saltos por verdadero de la condición con el número del terceto
   que viene.
2. Se completan los saltos por falso con el número guardado al reconocer el loop.

### Al terminar de reconocer el programa

Se invoca una sola vez al generador de assembler.

## Controles semánticos

Mientras agrega los tercetos, esta etapa verifica que las variables utilizadas estén declaradas, que no se declaren dos veces y que una función no se llame directamente a sí misma. Informa los errores semánticos correspondientes y continúa construyendo la lista.

## Resultado y comprobación

Al terminar el análisis del programa, la lista se escribe en `out/tercetos.txt`, incluso si se detectaron errores semánticos. Los destinos de saltos y llamadas deben quedar completos cuando se conozca la parte correspondiente del programa.

- Las operaciones aparecen en el orden definido por la precedencia y los paréntesis.
- Las asignaciones, comparaciones, salidas y llamadas representan las acciones del fuente.
- Los saltos de `if`, `else`, `and`, `or` y `loop ... until` llevan al lugar correcto.
- Los errores de declaración y recursión directa se informan sin detener la construcción de la lista.
- Los casos de prueba de RG producen los tercetos esperados.
