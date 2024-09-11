# SelectionSort
<pre><code>
using namespace std;

void selectionSort(int arr[], int size){
    for(int i=0; i < size-1; i++){
        int minimun = i;
        for(int j = i+1; j < size; j++){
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
void merge(int arr[], int left, int mid, int right) {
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
#include<iostream>
#include <fstream> 
#include <chrono>
#include <vector>
using namespace std;
void QuickSort(int arr[],int inicio, int final){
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
                arr[i]=arr[j]; /*intercambia A[i] con A[j] */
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
int main() {
    int size;
    cout<<"ingresar el largo del arreglo: "<< endl;
    cin>>size;
    int myarr[size];
    ifstream infile("mi_archivo.txt"); 
    if (!infile.is_open()) {
        cerr << "Error al abrir el archivo." << endl;
        return 1;
    }
    for (int i = 0; i < size; i++) {
        infile>>myarr[i];
    }
    infile.close();
    cout << "Arreglo leído del archivo:" << endl;
    for (int i = 0; i < size; i++) {
        cout << myarr[i] << " ";
    }
    cout << endl;
    auto start = chrono::high_resolution_clock::now();
    QuickSort(myarr, 0, size-1);
    auto end = chrono::high_resolution_clock::now();
    auto duration = chrono::duration_cast<chrono::microseconds>(end - start).count();
    cout << "Arreglo ordenado:" << endl;
    for (int i = 0; i < size; i++) {
        cout << myarr[i] << " ";
    }
    cout << endl;
    cout << "Tiempo de ejecución: " << duration << " microsegundos" << endl;
    return 0;
}
</code></pre>