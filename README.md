# Clase2.cpp
Problema 1
#include <iostream>

using namespace std;

// Definición de la estructura
struct Estudiante {
    char nombre[50];
    int edad;
    float promedio;
};

int main() {
    // Inicialización de una variable de tipo Estudiante
    Estudiante alumno = {"Carlos", 23, 8.8};

    // Declaración de un puntero que apunta a la dirección de memoria de 'alumno'
    Estudiante* ptr = &alumno;

    // 1. Acceso directo usando el operador punto (.)
    cout << "Acceso directo usando operador (.)" << endl;
    cout << "-----------------------------------" << endl;
    cout << "Nombre:   " << alumno.nombre << endl;
    cout << "Edad:     " << alumno.edad << endl;
    cout << "Promedio: " << alumno.promedio << endl;

    cout << "\n***********************************\n" << endl;

    // Modificación de datos a través del puntero
    ptr->edad = 25;
    ptr->promedio = 9.0;

    // 2. Acceso indirecto usando puntero y operador flecha (->)
    cout << "Acceso indirecto usando puntero (->)" << endl;
    cout << "------------------------------------" << endl;
    cout << "Nombre:   " << ptr->nombre << endl;
    cout << "Edad:     " << ptr->edad << endl;
    cout << "Promedio: " << ptr->promedio << endl;

    return 0;
}
