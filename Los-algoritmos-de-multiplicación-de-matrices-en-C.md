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
# main()
<pre><code>
int main() {
    srand(time(0));

    // Leer matrices desde archivos
    matrix matriz1, matriz2;
    leer_matriz_desde_archivo(matriz1, "matriz1.txt");
    leer_matriz_desde_archivo(matriz2, "matriz2.txt");

    // Medición del tiempo para multiplicación tradicional
    auto start1 = chrono::high_resolution_clock::now();
    matrix resultado(matriz1.getRows(), matriz2.getCols());
    multiplicar_matrices(matriz1, matriz2, resultado);
    //cout << "Resultado tradicional: "<< endl;
    //ver_matriz(resultado);
    auto end1 = chrono::high_resolution_clock::now();
    auto duration1 = chrono::duration_cast<chrono::microseconds>(end1 - start1).count();
    cout << "Tiempo de ejecución tradicional: " << duration1 << " microsegundos" << endl;

    // Medición del tiempo para multiplicación usando Strassen
    auto start = chrono::high_resolution_clock::now();
    matrix resultado_strassen(matriz1.getRows(), matriz2.getCols());
    Strassen(matriz1, matriz2, resultado_strassen, matriz1.getRows());
    //cout << "Resultado Strassen: "<< endl;
    //ver_matriz(resultado_strassen);
    auto end = chrono::high_resolution_clock::now();
    auto duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    cout << "Tiempo de ejecución Strassen: " << duration << " microsegundos" << endl;

    // Medición del tiempo para multiplicación optimizada
    auto start2 = chrono::high_resolution_clock::now();
    matrix resultado_opti(matriz1.getRows(), matriz2.getCols());
    multiplicar_matrices_opti(matriz1, matriz2, resultado_opti);
    //cout << "Resultado Opti: "<< endl;
    //ver_matriz(resultado_opti);
    auto end2 = chrono::high_resolution_clock::now();
    auto duration2 = chrono::duration_cast<chrono::microseconds>(end2 - start2).count();
    cout << "Tiempo de ejecución optimizado: " << duration2 << " microsegundos" << endl;
    return 0;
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
<pre><code>
// Función para la multiplicación usando Strassen (simplificada)
void Strassen(const matrix& A, const matrix& B, matrix& C, int n) {
    if (n <= 64) {  // condicion para usar la multiplicación tradicional, con 64 porque es 2 elevado a 6 y optimiza mucha memoria y tiempo ya que una matriz de 64 se demora 1 segundo primedio. que es un tiempo optimo.
        multiplicar_matrices(A, B, C);
        return;
    }
    int halfSize = n / 2;
    matrix A11(halfSize, halfSize);
    matrix A12(halfSize, halfSize);
    matrix A21(halfSize, halfSize);
    matrix A22(halfSize, halfSize);
    matrix B11(halfSize, halfSize);
    matrix B12(halfSize, halfSize);
    matrix B21(halfSize, halfSize);
    matrix B22(halfSize, halfSize);
    // División de matrices y operaciones de Strassen, minimizando creaciones de temporales
    matrix Temp1(halfSize, halfSize);
    matrix Temp2(halfSize, halfSize);
    matrix M1(halfSize, halfSize);
    matrix M2(halfSize, halfSize);
    matrix M3(halfSize, halfSize);
    matrix M4(halfSize, halfSize);
    matrix M5(halfSize, halfSize);
    matrix M6(halfSize, halfSize);
    matrix M7(halfSize, halfSize);
    // M1 = (A11 + A22) * (B11 + B22)
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp1[i][j] = A[i][j] + A[i + halfSize][j + halfSize];
            Temp2[i][j] = B[i][j] + B[i + halfSize][j + halfSize];
        }
    }
    Strassen(Temp1, Temp2, M1, halfSize);
    // M2 = (A21 + A22) * B11
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp1[i][j] = A[i + halfSize][j] + A[i + halfSize][j + halfSize];
        }
    }
    Strassen(Temp1, B11, M2, halfSize);
    // M3 = A11 * (B12 - B22)
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp2[i][j] = B[i][j + halfSize] - B[i + halfSize][j + halfSize];
        }
    }
    Strassen(A11, Temp2, M3, halfSize);
    // M4 = A22 * (B21 - B11)
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp2[i][j] = B[i + halfSize][j] - B[i][j];
        }
    }
    Strassen(A22, Temp2, M4, halfSize);
    // M5 = (A11 + A12) * B22
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp1[i][j] = A[i][j] + A[i][j + halfSize];
        }
    }
    Strassen(Temp1, B22, M5, halfSize);
    // M6 = (A21 - A11) * (B11 + B12)
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp1[i][j] = A[i + halfSize][j] - A[i][j];
            Temp2[i][j] = B[i][j] + B[i][j + halfSize];
        }
    }
    Strassen(Temp1, Temp2, M6, halfSize);
    // M7 = (A12 - A22) * (B21 + B22)
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            Temp1[i][j] = A[i][j + halfSize] - A[i + halfSize][j + halfSize];
            Temp2[i][j] = B[i + halfSize][j] + B[i + halfSize][j + halfSize];
        }
    }
    Strassen(Temp1, Temp2, M7, halfSize);
    // Combinación de resultados
    for (int i = 0; i < halfSize; ++i) {
        for (int j = 0; j < halfSize; ++j) {
            C[i][j] = M1[i][j] + M4[i][j] - M5[i][j] + M7[i][j];
            C[i][j + halfSize] = M3[i][j] + M5[i][j];
            C[i + halfSize][j] = M2[i][j] + M4[i][j];
            C[i + halfSize][j + halfSize] = M1[i][j] - M2[i][j] + M3[i][j] + M6[i][j];
        }
    }
}</code></pre>