# ordenado
<pre><code>
cont = 0
nombre_archivo = 'mi_archivo.txt'
cantidad_de_numeros = int(input("¿Cuántos números generar?: "))
with open(nombre_archivo, 'w') as archivo:
    archivo.write(f"{cantidad_de_numeros}\n")
    while cont < cantidad_de_numeros:
        numero = cont
        archivo.write(f"{numero}\n") 
        cont += 1
    archivo.close()
print(f"Archivo '{nombre_archivo}' creado y {cantidad_de_numeros} números escritos exitosamente.")
</code></pre>
# Random
<pre><code>
import random
cont = 0
nombre_archivo = 'mi_archivo.txt'
cantidad_de_numeros = int(input("¿Cuántos números generar?: "))
with open(nombre_archivo, 'w') as archivo:
    archivo.write(f"{cantidad_de_numeros}\n")
    while cont < cantidad_de_numeros:
        numero = random.randint(1, 1000)
        archivo.write(f"{numero}\n") 
        cont += 1
    archivo.close()
print(f"Archivo '{nombre_archivo}' creado y {cantidad_de_numeros} números escritos exitosamente.")
</code></pre>
# Parcialmente Ordenado
<pre><code>
import random
cont = 0
nombre_archivo = 'mi_archivo.txt'
cantidad = int(input("¿Cuántos números generar?: "))
with open(nombre_archivo, 'w') as archivo:
    archivo.write(f"{cantidad}\n")
    numeros = list(range(1, cantidad + 1))
    inicio_segmento = random.randint(1, cantidad - 1)
    segmento = numeros[inicio_segmento:]
    random.shuffle(segmento)
    numero = numeros[:inicio_segmento] + segmento
    for i in numero:
        archivo.write(f"{i}\n")
    archivo.close()
print(f"Archivo '{nombre_archivo}' creado y {cantidad} números escritos exitosamente.")
</code></pre>
# SemiOrdenado
<pre><code>
import random
nombre_archivo = 'mi_archivo.txt'
cantidad = int(input("¿Cuántos números generar?: "))
with open(nombre_archivo, 'w') as archivo:
    archivo.write(f"{cantidad}\n")
    ordenados = list(range(1, cantidad // 2 + 1))
    desordenados = list(range(cantidad // 2 + 1, cantidad + 1))
    random.shuffle(desordenados)
    numero = ordenados + desordenados
    for i in numero:
        archivo.write(f"{i}\n")
    archivo.close()
print(f"Archivo '{nombre_archivo}' creado y {cantidad} números escritos exitosamente.")
</code></pre>