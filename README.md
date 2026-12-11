# PRESTAMOS-DE-BIBLIOTECA
EXAMEN FINAL
CASO 3: PRÉSTAMOS DE BIBLIOTECA
Datos del estudiante
Nombre: Abel Manuel Martín Morillo Matrícula: [2025-1659]

Descripción del proyecto
Este proyecto consiste en desarrollar un sistema de préstamos de biblioteca utilizando C# y Windows Forms en Visual Studio Community.

El sistema permite registrar préstamos de libros, calcular la fecha límite de devolución y determinar la mora correspondiente cuando un libro se devuelve después de la fecha establecida.

Herramientas utilizadas
Lenguaje: C#
Entorno: Visual Studio Community
Interfaz gráfica: Windows Forms
Controles: TextBox, Label, Button y DateTimePicker
Validaciones: ErrorProvider
Mensajes: MessageBox
Datos de entrada
El sistema solicita:

Nombre del estudiante.
Código del libro.
Título del libro.
Fecha del préstamo.
Cantidad de días del préstamo.
Fecha de devolución.
Proceso
El usuario introduce los datos del préstamo.
El programa valida los campos.
Se calcula la fecha límite sumando los días del préstamo a la fecha inicial.
Se bloquean los campos después de prestar.
Al devolver el libro, se calcula el retraso.
Por cada día de retraso se cobran RD$25.
Se calcula y acumula la mora.
Se desbloquean los campos para otro préstamo.
Fórmulas utilizadas
Fecha límite = Fecha préstamo + Días

Días de retraso = Máximo(0, Fecha devolución - Fecha límite)

Mora = Días de retraso * 25

Caso de prueba
Estudiante: Marta López Código: 1001 Libro: Lógica Fecha préstamo: 01/12/2026 Días: 3 Fecha límite: 04/12/2026 Fecha devolución: 08/12/2026

Resultados esperados
Días de retraso: 4 Mora por día: RD$25.00 Mora total: RD$100.00

Validaciones
El nombre solo acepta letras y espacios.
El código debe contener exactamente 4 dígitos.
El título no puede estar vacío.
Los días deben estar entre 1 y 15.
La devolución no puede ser anterior al préstamo.
Botones
Prestar: Registra el préstamo y calcula la fecha límite.

Devolver: Calcula el retraso, determina la mora y registra la devolución.

Salir: Solicita confirmación antes de cerrar el programa.


Conclusión
Este proyecto permitió aplicar conocimientos de programación en C#, utilizando estructuras condicionales, métodos, variables, validaciones y controles de Windows Forms.

El sistema facilita el registro de préstamos de libros y el cálculo automático de multas por retraso.


<img width="792" height="387" alt="image" src="https://github.com/user-attachments/assets/4ef44de1-c8c7-4beb-b45a-ef15802557c3" />

<img width="828" height="417" alt="image" src="https://github.com/user-attachments/assets/37105a1a-76a8-4745-aa31-57bf1355528b" />

