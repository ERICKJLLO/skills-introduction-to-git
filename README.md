#  de estudio — Sistema de Atención en Sala de Urgencias

## Objetivo de la práctica

La práctica implementa una sala de urgencias usando exclusivamente una **Lista Doblemente Enlazada**.

La lista contiene nodos cuyos valores son objetos `Paciente`.

Las operaciones de los puntos 2 al 7 deben cumplir:

- No usar listas, diccionarios, tuplas, pilas, colas ni otras colecciones auxiliares.
- No crear nodos nuevos para realizar reordenamientos.
- No copiar ni intercambiar los datos de los pacientes entre nodos.
- Las transformaciones deben hacerse modificando directamente `next` y `prev`.
- En eliminaciones, los nodos deben quedar desconectados correctamente.
- En movimientos, se deben conservar los nodos originales.

---

# Punto 1 — Registrar paciente

## Qué pide

Agregar pacientes al **final** de la lista.

La operación utilizada es:

```python
lista.append(Paciente(...))
```

## Qué debes entender

Registrar al final significa que el nuevo paciente queda después del nodo que anteriormente era la cola.

Ejemplo:

```text
Antes:

A <--> B <--> C

Después de registrar D:

A <--> B <--> C <--> D
```

No hay reordenamiento en este punto. Es simplemente una inserción al final.

---

# Punto 2 — Atención Prioritaria Inmediata

## Qué pide

Mover al inicio todos los pacientes que cumplan simultáneamente:

```python
categoria == "tercera_edad"
```

y

```python
nivel_triage == 1
```

Además, deben conservar su orden relativo original.

## Ejemplo

Antes:

```text
A(tercera_edad,1)
B(adulto,2)
C(tercera_edad,1)
D(pediatria,3)
E(tercera_edad,1)
```

Después:

```text
A
C
E
B
D
```

El orden de los prioritarios continúa siendo:

```text
A -> C -> E
```

## Idea del algoritmo

Se recorre la lista una sola vez.

Cuando se encuentra un paciente prioritario:

1. Se guarda su siguiente nodo.
2. Se desconecta de la lista principal.
3. Se agrega al final de una cadena temporal formada únicamente por los nodos prioritarios.
4. Se continúa recorriendo la lista original.
5. Al final, esa cadena de prioritarios se conecta delante de la lista restante.

## Fragmento importante

```python
siguiente = actual.next
```

Esto es necesario porque después se van a modificar los enlaces del nodo actual.

Si se modifica `actual.next` primero y no se guarda el siguiente nodo, se puede perder el acceso al resto de la lista.

## Desconectar un nodo

Si el nodo tiene anterior:

```python
actual.prev.next = siguiente
```

El nodo anterior deja de apuntar al actual y pasa a apuntar al siguiente.

Si el nodo era la cabeza:

```python
lista.head = siguiente
```

Luego:

```python
if siguiente is not None:
    siguiente.prev = actual.prev
```

El siguiente nodo debe apuntar hacia atrás al anterior.

Si no existe siguiente:

```python
lista.tail = actual.prev
```

significa que el nodo eliminado/movido era la cola.

Finalmente:

```python
actual.prev = None
actual.next = None
```

El nodo queda desconectado.

## Estabilidad

La estabilidad se consigue agregando cada nuevo prioritario al **final** de la cadena de prioritarios.

Por ejemplo:

```text
Primero encontrado: A
Segundo encontrado: C
Tercero encontrado: E
```

Se construye:

```text
A <--> C <--> E
```

y no:

```text
E <--> C <--> A
```

---

# Punto 3 — Depuración de Consulta Externa

## Qué pide

Eliminar todos los pacientes que cumplan:

```python
categoria == "adulto"
```

y:

```python
nivel_triage > 3
```

## Ejemplo

Antes:

```text
A(adulto,4)
B(pediatria,2)
C(adulto,2)
D(adulto,5)
E(tercera_edad,1)
```

Después:

```text
B(pediatria,2)
C(adulto,2)
E(tercera_edad,1)
```

## Estructura principal

```python
actual = lista.head

while actual is not None:
```

Se recorre toda la lista.

Antes de eliminar:

```python
siguiente = actual.next
```

Esto es fundamental.

Después de desconectar `actual`, todavía necesitamos saber cuál era el siguiente nodo para continuar el recorrido.

## Caso: nodo en medio

```text
A <--> B <--> C
       ↑
    eliminar
```

Se realiza conceptualmente:

```text
A.next = C
C.prev = A
```

Resultado:

```text
A <--> C
```

## Caso: nodo cabeza

```text
B <--> C <--> D
↑
eliminar
```

La nueva cabeza es `C`.

```python
lista.head = siguiente
```

## Caso: nodo cola

```text
A <--> B <--> C
              ↑
           eliminar
```

La nueva cola es `B`.

```python
lista.tail = actual.prev
```

## Desconexión

Al final:

```python
actual.prev = None
actual.next = None
```

El nodo eliminado queda separado de la lista.

---

# Punto 4 — Aislamiento por Zona de Contagio

## Qué pide

Dados dos identificadores:

```text
id_inicio
id_fin
```

se deben extraer exclusivamente los nodos que están **estrictamente entre ellos**.

Los nodos identificados por `id_inicio` e `id_fin` permanecen en la lista principal.

## Ejemplo

Lista:

```text
A <--> B <--> C <--> D <--> E
```

Si:

```text
inicio = A
fin = E
```

se extrae:

```text
B <--> C <--> D
```

La lista principal queda:

```text
A <--> E
```

Y la lista de aislamiento:

```text
B <--> C <--> D
```

## Importante

No se copian los pacientes.

Los mismos nodos se desconectan de una lista y se conectan a la otra.

---

## Caso normal

Si:

```text
primero = inicio
ultimo = fin
```

entonces:

```python
bloque_inicio = primero.next
bloque_fin = ultimo.prev
```

`bloque_inicio` es el primer nodo que se va a aislar.

`bloque_fin` es el último nodo que se va a aislar.

## Desconectar el bloque

```python
primero.next = ultimo
```

El nodo inicial ahora apunta directamente al nodo final.

```python
ultimo.prev = primero
```

El nodo final ahora apunta directamente al inicial.

Por tanto:

```text
Antes:

A <--> B <--> C <--> D <--> E

Después:

A <--> E
```

Mientras que el bloque:

```text
B <--> C <--> D
```

se separa haciendo:

```python
bloque_inicio.prev = None
bloque_fin.next = None
```

Resultado:

```text
Lista principal:

A <--> E

Lista aislamiento:

B <--> C <--> D
```

---

## Caso: IDs inexistentes

Si alguno no existe:

```python
if inicio is None or fin is None:
```

No se modifica la lista principal.

La lista de aislamiento queda vacía.

---

## Caso: no hay nodos intermedios

Si los nodos son consecutivos:

```text
A <--> B <--> C
```

y se pide entre `A` y `B`, no hay nada estrictamente entre ellos.

La lista principal no cambia.

La lista de aislamiento queda vacía.

---

## Caso: mismo nodo

Si:

```text
id_inicio == id_fin
```

no existe un tramo intermedio.

---

## Caso: orden inverso

Ejemplo:

```text
A <--> B <--> C <--> D <--> E
```

Si se reciben:

```text
id_inicio = D
id_fin = B
```

el algoritmo debe detectar que `D` aparece después de `B`.

El tramo intermedio correcto es:

```text
C
```

La idea es determinar cuál de los dos nodos aparece primero físicamente en la lista y cuál aparece después.

---

# Punto 5 — Inversión Condicional de Flujo

## Qué pide

Contar:

- pacientes de categoría `pediatria`
- pacientes de categoría `adulto`

Solo se invierte la lista cuando:

```python
cantidad_pediatria > cantidad_adulto
```

## Ejemplo

Si hay:

```text
Pediatria = 4
Adulto = 2
```

se invierte.

Si hay:

```text
Pediatria = 2
Adulto = 4
```

no se invierte.

Si hay:

```text
Pediatria = 3
Adulto = 3
```

tampoco se invierte porque la condición exige que pediatría sea estrictamente mayor.

---

## ¿Cómo se invierte?

Una lista:

```text
A <--> B <--> C <--> D
```

tiene:

```text
A.next = B
B.next = C
C.next = D
```

y:

```text
B.prev = A
C.prev = B
D.prev = C
```

Al invertir cada nodo:

```python
actual.next = actual.prev
actual.prev = siguiente
```

se intercambian físicamente las direcciones de recorrido.

El resultado será:

```text
D <--> C <--> B <--> A
```

Finalmente:

```python
lista.head = lista.tail
lista.tail = cabeza_original
```

La antigua cola se convierte en la nueva cabeza y la antigua cabeza en la nueva cola.

## Por qué se guarda `siguiente`

Antes de modificar:

```python
actual.next = actual.prev
```

se guarda:

```python
siguiente = actual.next
```

Así se conserva el camino para continuar procesando los nodos.

---

# Punto 6 — Reorganización Multicriterio Estable

## Qué pide

Ordenar toda la lista mediante:

### Criterio 1

Triage ascendente:

```text
1
2
3
4
5
```

### Criterio 2

En caso de empate de triage:

```text
tercera_edad
pediatria
adulto
```

### Criterio 3

Estabilidad.

Si dos pacientes tienen el mismo triage y categoría, mantienen su orden original.

---

## Ejemplo

Pacientes:

```text
A: triage 2, adulto
B: triage 1, pediatria
C: triage 2, tercera_edad
D: triage 2, adulto
E: triage 1, tercera_edad
```

Resultado:

```text
E: triage 1, tercera_edad
B: triage 1, pediatria
C: triage 2, tercera_edad
A: triage 2, adulto
D: triage 2, adulto
```

Observa que:

```text
A
D
```

tenían el mismo triage y categoría, por lo que permanecen:

```text
A -> D
```

---

## Prioridad

La función de prioridad utiliza conceptualmente:

```python
(nivel_triage, prioridad_categoria)
```

La categoría se representa como:

```text
tercera_edad = 0
pediatria = 1
adulto = 2
```

Por ejemplo:

```text
Paciente A:
triage = 2
categoria = adulto

prioridad = (2, 2)
```

Mientras:

```text
Paciente B:
triage = 2
categoria = tercera_edad

prioridad = (2, 0)
```

Como:

```text
(2, 0) < (2, 2)
```

B debe aparecer primero.

---

## Estabilidad

La condición:

```python
prioridad(cursor.value) <= prioridad(actual.value)
```

es importante para la estabilidad.

Cuando la prioridad es igual, el nuevo nodo se coloca después de los nodos que ya tienen esa misma prioridad.

Ejemplo:

```text
A: (2, adulto)
B: (2, adulto)
C: (2, adulto)
```

El resultado continúa siendo:

```text
A -> B -> C
```

y no:

```text
C -> B -> A
```

---

# Punto 7 — Intercalado de Emergencia 2:1

## Qué pide

Intercalar:

```text
2 pacientes de lista principal
1 paciente de lista derivados
```

Repetidamente.

## Ejemplo

Principal:

```text
P1 <--> P2 <--> P3 <--> P4 <--> P5 <--> P6
```

Derivados:

```text
D1 <--> D2 <--> D3
```

Resultado:

```text
P1 <--> P2 <--> D1 <--> P3 <--> P4 <--> D2 <--> P5 <--> P6 <--> D3
```

---

## Contador

El contador controla el 2:1.

Conceptualmente:

```text
contador = 0
P1 -> contador = 1
P2 -> contador = 2
D1 -> contador = 0
P3 -> contador = 1
P4 -> contador = 2
D2 -> contador = 0
```

La condición importante es:

```python
if contador == 2 and deriv_actual is not None:
```

---

## No se crean nodos

El nodo:

```text
D1
```

ya existe.

Simplemente se desconecta de:

```text
lista_derivados
```

y se conecta a:

```text
lista principal
```

Por eso cumple la restricción de modificación in-place.

---

## Si sobran derivados

Principal:

```text
P1 <--> P2
```

Derivados:

```text
D1 <--> D2 <--> D3
```

Primero:

```text
P1 <--> P2 <--> D1
```

Después se agregan los restantes:

```text
P1 <--> P2 <--> D1 <--> D2 <--> D3
```

---

## Si sobran pacientes principales

Principal:

```text
P1 <--> P2 <--> P3 <--> P4 <--> P5
```

Derivados:

```text
D1
```

Resultado:

```text
P1 <--> P2 <--> D1 <--> P3 <--> P4 <--> P5
```

El remanente de la lista principal conserva su orden.

---

## Si no hay derivados

No hay nada que intercalar.

La lista principal permanece igual.

---

## Si la principal está vacía

Los nodos de derivados pasan a ser la lista principal.

---

## Al finalizar

La lista derivada debe quedar:

```text
head = None
tail = None
```

Todos los nodos deben pertenecer a la lista principal.

---

# Modificaciones que podrían pedir en la sustentación

## 1. Cambiar los IDs del Punto 4

Actualmente pueden utilizarse IDs concretos para demostrar el punto.

La profesora podría pedir:

> "Ahora aísle entre P-102 y P-108."

Se deben cambiar los identificadores usados en la búsqueda.

El algoritmo no debería necesitar modificaciones adicionales.

---

# 2. Hacer el Punto 4 más general

En lugar de tener IDs escritos dentro de la función:

```python
def punto_4(lista):
```

podría convertirse conceptualmente en:

```python
def punto_4(lista, id_inicio, id_fin):
```

y utilizar:

```python
inicio = lista.find_by_id(id_inicio)
fin = lista.find_by_id(id_fin)
```

Así se puede ejecutar con diferentes pares de pacientes.

---

# 3. Cambiar la condición del Punto 5

Original:

```python
cantidad_pediatria > cantidad_adulto
```

Posibles modificaciones:

```python
cantidad_adulto > cantidad_pediatria
```

o:

```python
cantidad_pediatria == cantidad_adulto
```

Debes entender que esa condición decide si se ejecuta la inversión.

---

# 4. Cambiar el orden de categorías del Punto 6

Actual:

```text
tercera_edad
pediatria
adulto
```

Podrían pedir:

```text
adulto
pediatria
tercera_edad
```

La prioridad de categoría tendría que cambiar.

---

# 5. Cambiar el criterio principal del Punto 6

Podrían pedir:

> "Primero ordene por categoría y después por triage."

Eso cambia el orden de los criterios utilizados para comparar pacientes.

Debes saber explicar que el criterio actual es:

```text
triage → categoría → estabilidad
```

---

# 6. Cambiar el Punto 7 de 2:1 a 1:1

Actual:

```text
P1 P2 D1
P3 P4 D2
P5 P6 D3
```

Para 1:1:

```text
P1 D1 P2 D2 P3 D3
```

La lógica del contador debe cambiar para insertar un derivado después de cada paciente principal.

---

# 7. Cambiar el Punto 7 de 2:1 a 3:1

Resultado esperado:

```text
P1 P2 P3 D1
P4 P5 P6 D2
P7 P8 P9 D3
```

La condición que controla la inserción debe representar tres pacientes principales en lugar de dos.

---

# 8. Agregar pacientes de prueba

Podrían pedir:

```python
lista.append(
    Paciente("P-120", "pediatria", 1)
)
```

o cualquier otra combinación válida.

Debes saber predecir qué puntos se ven afectados por ese nuevo paciente.

---

# Casos borde que debes saber probar

## Punto 2

- Lista vacía.
- Ningún paciente prioritario.
- Todos los pacientes prioritarios.
- Un solo paciente prioritario.
- Varios prioritarios separados.
- Prioritario en cabeza.
- Prioritario en cola.

## Punto 3

- Lista vacía.
- Ningún paciente para eliminar.
- Eliminar cabeza.
- Eliminar nodo intermedio.
- Eliminar cola.
- Eliminar varios consecutivos.
- Eliminar todos los nodos.

## Punto 4

- ID inexistente.
- Ambos IDs inexistentes.
- Mismo ID.
- IDs consecutivos.
- IDs con varios nodos intermedios.
- IDs en orden normal.
- IDs en orden inverso.

## Punto 5

- Más pediatría.
- Más adultos.
- Igual cantidad.

## Punto 6

- Triage diferentes.
- Mismo triage y categorías diferentes.
- Mismo triage y misma categoría.
- Todos con la misma prioridad.

## Punto 7

- Principal y derivados con la misma cantidad.
- Principal más larga.
- Derivados más larga.
- Principal vacía.
- Derivados vacía.
- Ambas vacías.

---

# Preguntas de sustentación que podrían hacer

## ¿Por qué se guarda `actual.next` antes de modificar el nodo?

Porque al modificar `next` podemos perder la referencia al siguiente nodo. Guardándolo antes podemos continuar el recorrido.

---

## ¿Por qué se modifican `next` y `prev`?

Porque la estructura es doblemente enlazada y cada relación debe mantenerse correctamente en las dos direcciones.

---

## ¿Por qué no se puede intercambiar el `value`?

Porque el ejercicio exige mover físicamente los nodos. Intercambiar los datos simularía un movimiento sin cambiar la posición física de los nodos.

---

## ¿Por qué no se crean nodos nuevos en los puntos 2 al 7?

Porque el enunciado exige modificación in-place utilizando los nodos existentes.

---

## ¿Qué significa modificación in-place?

Significa modificar directamente la estructura existente mediante sus referencias, en este caso `next` y `prev`, sin construir otra colección para almacenar los elementos.

---

## ¿Cómo sabes que un nodo es la cabeza?

Cuando:

```python
actual.prev is None
```

---

## ¿Cómo sabes que un nodo es la cola?

Cuando:

```python
actual.next is None
```

---

## ¿Qué pasa al eliminar un nodo del medio?

Si tenemos:

```text
A <--> B <--> C
```

y eliminamos B:

```text
A.next = C
C.prev = A
```

Resultado:

```text
A <--> C
```

---

## ¿Qué pasa si eliminas la cabeza?

La cabeza pasa a ser el siguiente nodo:

```python
lista.head = siguiente
```

y su `prev` debe quedar en:

```python
None
```

---

## ¿Qué pasa si eliminas la cola?

La cola pasa a ser el nodo anterior:

```python
lista.tail = actual.prev
```

y su `next` debe quedar en:

```python
None
```

---

## ¿Por qué el Punto 2 conserva el orden de los prioritarios?

Porque cada prioritario encontrado se agrega al final de la cadena de prioritarios.

Si se encuentran:

```text
A → C → E
```

se mantienen:

```text
A → C → E
```

---

## ¿Por qué el Punto 6 es estable?

Porque cuando dos pacientes tienen la misma prioridad, el algoritmo no coloca al nuevo antes del que ya estaba; lo coloca después de los que tienen una prioridad menor o igual.

---

## ¿Qué significa que la lista de derivados quede vacía?

Debe terminar con:

```text
head = None
tail = None
```

Los nodos no se destruyen: sus referencias pasan a formar parte de la lista principal.

---

# Mini-guía para recordar los punteros

## Insertar después de un nodo

Si tienes:

```text
A <--> C
```

y quieres insertar B:

```text
A <--> B <--> C
```

debes conseguir:

```python
A.next = B
B.prev = A
B.next = C
C.prev = B
```

---

## Eliminar un nodo

Si tienes:

```text
A <--> B <--> C
```

y B sale:

```python
A.next = C
C.prev = A
```

---

## Desconectar completamente un nodo

```python
nodo.prev = None
nodo.next = None
```

---

## Invertir un nodo

Antes:

```text
A <--> B
```

En B:

```text
B.prev = A
B.next = C
```

Para invertir:

```python
siguiente = B.next
B.next = B.prev
B.prev = siguiente
```

La idea es intercambiar las direcciones.

---

# Reglas que NO debes olvidar

1. No usar listas auxiliares.
2. No usar diccionarios como estructuras de almacenamiento.
3. No usar tuplas como colección auxiliar.
4. No usar pilas.
5. No usar colas.
6. No crear nodos nuevos para reordenar.
7. No intercambiar los `value`.
8. Trabajar con los nodos existentes.
9. Modificar `next` y `prev`.
10. Mantener correctamente `head`.
11. Mantener correctamente `tail`.
12. En eliminaciones, desconectar el nodo eliminado.
13. En movimientos, guardar `next` antes de cambiar enlaces.
14. Mantener la estabilidad cuando el requisito la exige.
15. La lista de derivados debe quedar vacía después del Punto 7.

---

# Estrategia para la sustentación

Cuando la profesora te pida modificar algo, piensa en este orden:

### 1. ¿Qué nodo estoy moviendo?

Identifica:

```text
actual
```

### 2. ¿Qué había antes?

```text
actual.prev
```

### 3. ¿Qué había después?

```text
actual.next
```

### 4. ¿Estoy eliminando o moviendo?

Si eliminas:

```text
anterior ↔ siguiente
```

deben quedar conectados.

Si mueves:

```text
nodo
```

debe desconectarse primero y luego conectarse en su nueva posición.

### 5. ¿Tengo que actualizar `head`?

Si estás trabajando con el primer nodo, probablemente sí.

### 6. ¿Tengo que actualizar `tail`?

Si estás trabajando con el último nodo, probablemente sí.

### 7. ¿Estoy guardando el siguiente nodo antes de modificar enlaces?

Normalmente:

```python
siguiente = actual.next
```

debe hacerse antes de modificar `actual.next`.

---

# Tres modificaciones que deberías practicar primero

## Cambio 1 — Punto 4

Practica cambiar:

```text
P-103 → P-109
```

por:

```text
P-102 → P-108
```

y también:

```text
P-109 → P-103
```

---

## Cambio 2 — Punto 6

Practica cambiar:

```text
tercera_edad → pediatria → adulto
```

por:

```text
adulto → pediatria → tercera_edad
```

y verifica que la estabilidad se conserve.

---

## Cambio 3 — Punto 7

Practica transformar:

```text
2 principales → 1 derivado
```

en:

```text
3 principales → 1 derivado
```

y después en:

```text
1 principal → 1 derivado
```

Si entiendes esos tres cambios, tendrás que modificar muy poco código durante una prueba práctica.
