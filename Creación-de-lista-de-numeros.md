# ordenado
`import random

cont = 0
nombre_archivo = 'mi_archivo.txt'
cantidad_de_numeros = int(input("¿Cuántos números generar?: "))

with open(nombre_archivo, 'w') as archivo:
    while cont < cantidad_de_numeros:
        numero = cont
        archivo.write(f"{numero}\n") 
        cont += 1
    archivo.close()
print(f"Archivo '{nombre_archivo}' creado y {cantidad_de_numeros} números escritos exitosamente.")`