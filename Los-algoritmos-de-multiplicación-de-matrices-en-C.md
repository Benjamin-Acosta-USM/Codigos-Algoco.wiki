# Definición de las matrices
<pre><code>
#include <iostream>
#include <vector>
#include <chrono>
#include <fstream>
#include <cstdlib> // para rand()
using namespace std;
class matrix {
private:
    int rows, cols;
    vector<int> data;
public:
    matrix(int filas = 0, int columnas = 0) : rows(filas), cols(columnas), data(filas * columnas) {}
    int* operator[](int i) {
        return &data[i * cols];
    }
    const int* operator[](int i) const {
        return &data[i * cols];
    }
    int getRows() const { return rows; }
    int getCols() const { return cols; }
};
</code></pre>
# funcion para ver matrices y leer las matrices del archivo.txt 
<pre><code>
void ver_matriz(matrix& matriz) {
    int filas = matriz.getRows();
    int columnas = matriz.getCols();
    for (int i = 0; i < filas; ++i) {
        for (int j = 0; j < columnas; ++j) {
            cout <<matriz[i][j]<< " ";
        }
        cout << endl;
    }
}
// Función para leer una matriz desde un archivo
void leer_matriz_desde_archivo(matrix& matriz, const string& nombre_archivo) {
    ifstream infile(nombre_archivo);
    if (!infile.is_open()) {
        cerr << "Error al abrir el archivo " << nombre_archivo << endl;
        exit(1);
    }
    int filas, columnas;
    infile >> filas >> columnas; // Leer las dimensiones de la matriz
    matriz = matrix(filas, columnas);
    // Leer los valores de la matriz
    for (int i = 0; i < filas; ++i) {
        for (int j = 0; j < columnas; ++j) {
            infile >> matriz[i][j];
        }
    }
    infile.close();
}
</code></pre>
# Algoritmo iterativo cúbico tradicional
<pre><code>
// Multiplicación de matrices tradicional
void multiplicar_matrices(const matrix& A, const matrix& B, matrix& C) {
    int filas1 = A.getRows();
    int columnas1 = A.getCols();
    int filas2 = B.getRows();
    int columnas2 = B.getCols();
    if (columnas1 != filas2) {//regla de las matrices, para casos generales
        cout << "No se pueden multiplicar las matrices" << endl;
        return;
    }
    for (int i = 0; i < filas1; ++i) {
        for (int j = 0; j < columnas2; ++j) {
            int sum = 0;
            for (int k = 0; k < columnas1; ++k) {
                sum += A[i][k] * B[k][j];//multiplicacion filas por columnas
            }
            C[i][j] = sum;
        }
    }
}
</code></pre>
# Algoritmo iterativo cúbico Optimizado
<pre><code>
// Transposición de una matriz
void transponer_matriz(matrix& matriz) {
    int filas = matriz.getRows();
    int columnas = matriz.getCols();
    matrix transpuesta(columnas, filas);
    for (int i = 0; i < filas; ++i) {
        for (int j = 0; j < columnas; ++j) {
            transpuesta[j][i] = matriz[i][j];
        }
    }
    matriz = move(transpuesta);
}

// Multiplicación optimizada (con transposición)
void multiplicar_matrices_opti(const matrix& matriz1, matrix& matriz2, matrix& resultado) {
    int filas1 = matriz1.getRows();
    int columnas1 = matriz1.getCols();
    int filas2 = matriz2.getRows();
    int columnas2 = matriz2.getCols();
    if (columnas1 != filas2) {//condición general para la multiplicación de matrices
        cout << "No es posible multiplicar las matrices debido a que el número de columnas de la primera matriz no es igual al número de filas de la segunda matriz." << endl;
        return;
    }
    transponer_matriz(matriz2);  // Transponer la segunda matriz para acceso más eficiente
    for (int i = 0; i < filas1; ++i) {
        for (int j = 0; j < columnas2; ++j) {
            int suma = 0;
            for (int l = 0; l < columnas1; ++l) {
                suma += matriz1[i][l] * matriz2[j][l];//debido a que la matriz esta transpuesta multiplicamos fila por fila
            }
            resultado[i][j] = suma;
        }
    }
}</code></pre>
# Algoritmo de Strassen