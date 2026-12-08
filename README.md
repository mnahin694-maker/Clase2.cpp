# Clase 2

### Problema 1
- modifique el codigo para poder cmabiar como minimo 2 campos de la estructura utilizando punteros

```cpp
#include <iostream>
using namespace std;

struct Curso{
    char nombre[50];
    int edad;
    float promedio;
};

int main()
{
    Curso estudiante = {"Carlos", 23, 8.8};

    // Puntero a estructura
    Curso *ptr = &estudiante;

    cout << "Acceso usando operador . :" << endl;
    cout << "-------------------------------"<< endl;
    cout << "Nombre: " << estudiante.nombre << endl;
    cout << "Edad: " << estudiante.edad << endl;
    cout << "Promedio: " << estudiante.promedio << endl;

    cout << "*******************************"<< endl;
 
  ptr->edad=25;
  ptr->promedio= 9;
    cout << "Acceso usando puntero y operador -> :" << endl;
    cout << "-------------------------------"<< endl;
    cout << "Nombre: " << ptr->nombre << endl;
    cout << "Edad: " << ptr->edad << endl;
    cout << "Promedio: " << ptr->promedio << endl;

    return 0;
}
```
### Problema 2
- Cree una variable ‘b=87’, asigne un alias para modificar su valor y el de ‘a’ a b=12 y a=64. Muestre los valores de ‘a’ y ‘b’, antes y después de cambiar su valores, a su vez las direcciones de memoria.

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 87;
    int &ref1 = a;
    int &ref2 = b;

    cout << "Antes de modificar"<< endl;
    cout << "Valor de 'a': " << a << endl;
    cout << "Direccion de 'a': " << &a << endl;
    cout << "Valor de 'b': " << b << endl;
    cout << "Direccion de 'b': " << &b << endl;
    
    ref1 = 64; 
    ref2 = 12;
    cout << "Despues de modificar"<<endl;
    cout << "Valor de 'a': " << a << endl;
    cout << "Direccion de 'a': " << &a << endl;
    cout << "Valor de 'b': " << b << endl;
    cout << "Direccion de 'b': " << &b << endl;

    return 0;
}
```
### Problema 3 
- Cree un namespace ‘Operacion’ que realice ambas operaciones sumar, identificado si es para suma de elementos en orden ‘Par’ o ‘Impar’.
- Agregar la función resta en los namespace Impar y Par, siguiendo el mismo criterio que en suma (operar con posiciones impares o pares).
```cpp
#include <iostream>

using namespace std;

// Declaracion de namespaces
namespace Operacion{
    namespace Impar{
    int suma(int a, int b, int c, int d){
        return a+c;
    }
    int resta(int a, int b, int c, int d){
        return a-c;
    }
    }
    namespace Par{
    int suma(int a, int b, int c, int d){
        return b+d;
    }

    int resta(int a, int b, int c, int d){
        return b-d;
    }
}
}

int main()
{
    cout << "Suma de impares: " << Operacion::Impar::suma(2,3,4,5) << endl;
    cout << "Resta de impares: " << Operacion::Impar::resta(2,3,4,5) << endl;
    cout << "Suma de pares: " << Operacion::Par::suma(2,3,4,5) << endl;
    cout << "Resta de pares: " << Operacion::Par::resta(2,3,4,5) << endl;

    return 0;
}
```
### Problema 4 
Genere una función multiplicar con 4 parámetros Calcular el producto de los 4 valores y validar que sean todos positivos sino mostrar 
msj : > [ERROR] Valor no valido
``` cpp
#include <iostream>
using namespace std;


int multiplicar(int, int, int, int);

int multiplicar(int a, int b, int c, int d){
    if(a<0 || b<0 || c<0 || d<0){
        cout<< "> [ERROR] Valor no valido"<<endl;
    }
else {
    return a*b*c*d;
}
}

int main() {
    cout << multiplicar(5, 6, 4, 6) <<endl;
    
    return 0;
}

```
