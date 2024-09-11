# SelectionSort
<pre><code>
using namespace std;

void selectionSort(int arr[], int size){
    for(int i=0; i < size-1; i++){
        int minimun = i;
        for(int j = i+1; j < size; j++){//busca el minimo y lo coloca al principio, asi recorriendo toda la lista
            if(arr[j] < arr[minimun]){
                minimun = j;
            }
        }
        if (minimun != i){
            int temp = arr[minimun];
            arr[minimun] = arr[i];
            arr[i] = temp;
        }
    }
}
</code></pre>
# MergeSort
<pre><code>
void merge(int arr[], int left, int mid, int right) {//divide a la mitad la lista y la vuelve los estractos dinamicos creando copias hasta terminar
    int n1 = mid - left + 1;
    int n2 = right - mid;
    vector<int> L(n1);
    vector<int> R(n2);
    for (int i = 0; i < n1; i++)
        L[i] = arr[left + i];
    for (int j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];
    int i = 0, j = 0, k = left;
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) {
            arr[k] = L[i];
            i++;
        } else {
            arr[k] = R[j];
            j++;
        }
        k++;
    }
    while (i < n1) {
        arr[k] = L[i];
        i++;
        k++;
    }
    while (j < n2) {
        arr[k] = R[j];
        j++;
        k++;
    }
}

void mergeSort(int arr[], int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }
}
</code></pre>
# QuickSort
<pre><code>
void QuickSort(int arr[],int inicio, int final){//con un pivote definido al principio va ordenando la lista dejando lo menores atras y con los mayores adelante
    int pivote=arr[inicio];
    int i=inicio;
    int j=final;
    do{
            while(arr[i]<pivote) i++;
            while(arr[j]>pivote) j--;
            if(i<=j)
            {
                double temp;
                temp=arr[i];
                arr[i]=arr[j];
                arr[j]=temp;
                i++;
                j--;
            }
        }
    while(i<=j);
    if(inicio<j){
        QuickSort(arr,inicio,j);
    }
    if(i<final){
        QuickSort(arr,i,final);
    }
}
</code></pre>
# main()
<pre><code>int main() {
    // Leer los datos desde el archivo
    ifstream infile("mi_archivo.txt"); 
    if (!infile.is_open()) {
        cerr << "Error al abrir el archivo." << endl;
        return 1;
    }

    // Leer el tamaño del arreglo
    int size;
    infile >> size;

    // Usar vector para almacenar el arreglo de forma dinámica
    vector<int> originalArr(size);

    // Leer los valores del archivo
    for (int i = 0; i < size; i++) {
        infile >> originalArr[i];
    }
    infile.close();

    //cout << "Arreglo leído del archivo:" << endl;
    //for (int i = 0; i < size; i++) {
    //    cout << originalArr[i] << " ";
    //}
    //cout << endl;

    // Crear copias del arreglo para cada algoritmo
    vector<int> arrSelection = originalArr;
    vector<int> arrMerge = originalArr;
    vector<int> arrQuick = originalArr;

    // Selection Sort
    auto start = chrono::high_resolution_clock::now();
    selectionSort(arrSelection.data(), size);
    auto end = chrono::high_resolution_clock::now();
    auto duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    //cout << "Arreglo ordenado por Selection Sort:" << endl;
    //for (int i = 0; i < size; i++) {
    //    cout << arrSelection[i] << " ";
    //}
    //cout << endl;
    cout << "Tiempo de ejecución (Selection Sort): " << duration << " microsegundos" << endl;

    // Merge Sort
    start = chrono::high_resolution_clock::now();
    mergeSort(arrMerge.data(), 0, size - 1);
    end = chrono::high_resolution_clock::now();
    duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    //cout << "Arreglo ordenado por Merge Sort:" << endl;
    //for (int i = 0; i < size; i++) {
    //    cout << arrMerge[i] << " ";
    //}
    //cout << endl;
    cout << "Tiempo de ejecución (Merge Sort): " << duration << " microsegundos" << endl;

    // Quick Sort
    start = chrono::high_resolution_clock::now();
    QuickSort(arrQuick.data(), 0, size - 1);
    end = chrono::high_resolution_clock::now();
    duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    //cout << "Arreglo ordenado por Quick Sort:" << endl;
    //for (int i = 0; i < size; i++) {
    //    cout << arrQuick[i] << " ";
    //}
    //cout << endl;
    cout << "Tiempo de ejecución (Quick Sort): " << duration << " microsegundos" << endl;

    // std::sort
    start = chrono::high_resolution_clock::now();
    sort(originalArr.begin(), originalArr.end());  // Usamos std::sort para ordenar el arreglo
    end = chrono::high_resolution_clock::now();
    duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    //cout << "Arreglo ordenado por sort:" << endl;
    //for (int i = 0; i < size; i++) {
    //    cout << originalArr[i] << " ";
    //}
    //cout << endl;
    cout << "Tiempo de ejecución (sort): " << duration << " microsegundos" << endl;

    return 0;
}
</code></pre>