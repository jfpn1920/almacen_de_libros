 <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:007ACC,100:5DADE2&height=260&section=header&text=Almac%C3%A9n%20de%20libros&desc=Bienvenidos%20usuarios%20a%20mi%20proyecto&fontSize=43&fontColor=ffffff&descSize=18&fontAlignY=38&descAlignY=58&animation=fadeIn"/>

<p align="justify">Este proyecto, llamado <b>almacén de libros</b>, fue desarrollado en <b>pseint</b> como un ejercicio práctico para fortalecer la lógica de programación mediante la creación de un sistema de gestión de libros desde la consola. El programa cuenta con un menú principal de siete opciones que permite <b>registrar, editar, eliminar, buscar, listar y consultar los detalles</b> de los libros almacenados, además de finalizar la ejecución. Cada libro contiene información como el título, autor, género, cantidad, precio, editorial y estado, junto con un identificador numérico único generado durante la ejecución. Para organizar estos datos, se utilizan ocho arreglos con una dimensión de <b>100 posiciones cada uno</b>. Durante su desarrollo se aplicaron conceptos fundamentales de programación, como variables, arreglos, estructuras condicionales, ciclos repetitivos y estructuras de selección, además de procesos para buscar, modificar, eliminar y reorganizar registros. Este proyecto permite poner en práctica los conocimientos adquiridos en PSeInt y sirve como base para desarrollar sistemas de gestión más avanzados utilizando otros lenguajes y tecnologías.</p>

<h2 align="center">⚙️ Funcionamiento del menú principal</h2>

### ➕ Registrar libro

<p align="justify">La opción <b>1) registrar libro</b> permite agregar un nuevo libro al almacén. Al comenzar el registro, el programa asigna un identificador mediante la variable <b>siguienteID</b>, que comienza en <b>1</b> y aumenta en uno después de cada asignación. A continuación, muestra el ID asignado y solicita el <b>título, autor, género, cantidad, precio, editorial y estado</b> del libro. Los datos se almacenan en la posición correspondiente de los arreglos <b>id, libro, autor, genero, cantidad, precio, editorial y estado</b>. Una vez completado el registro, la variable <b>totalLibros</b> aumenta en uno y se muestra el mensaje <b>"libro registrado correctamente."</b>. Aunque los arreglos tienen una dimensión de 100 posiciones, el código actual no comprueba si se ha alcanzado esa capacidad antes de registrar otro libro.</p>

### ✏️ Editar libro

<p align="justify">La opción <b>2) editar libro</b> permite modificar la información de un libro registrado. Primero, el programa comprueba si la variable <b>totalLibros</b> es igual a <b>0</b>. Si no hay libros registrados, muestra el mensaje <b>"no hay libros registrados."</b>. En caso contrario, presenta una lista con el ID, título, autor, género, cantidad, precio, editorial y estado de cada libro. Después, solicita el ID del libro que se desea editar y utiliza la variable lógica <b>encontrado</b>, inicializada en <b>falso</b>, para controlar el resultado de la búsqueda. Mediante un ciclo <b>para</b>, recorre los identificadores almacenados y los compara con el valor introducido. Si encuentra una coincidencia, cambia <b>encontrado</b> a <b>verdadero</b> y solicita los nuevos valores de los siete campos editables, actualizando directamente los arreglos correspondientes. Finalmente, muestra el mensaje <b>"libro editado correctamente."</b>. Si termina el recorrido sin encontrar el ID solicitado, presenta el mensaje <b>"no se encontró un libro con ese id."</b>.</p>

### 🗑️ Eliminar libro

<p align="justify">La opción <b>3) eliminar libro</b> permite eliminar un libro registrado mediante su identificador. Primero, el programa comprueba si existen libros almacenados. Si el almacén está vacío, muestra el mensaje <b>"no hay libros registrados."</b>. Si hay registros disponibles, presenta una lista con sus datos y solicita el ID del libro que se desea eliminar. A continuación, inicializa la variable <b>encontrado</b> con el valor <b>falso</b> y recorre los identificadores mediante un ciclo <b>para</b>. Cuando encuentra una coincidencia, cambia la variable a <b>verdadero</b>. Si el libro no ocupa la última posición registrada, utiliza el ciclo <b>para</b>, controlado por la variable <b>j</b>, para desplazar una posición hacia la izquierda los datos posteriores en los ocho arreglos. Después, disminuye <b>totalLibros</b> en uno y muestra el mensaje <b>"libro eliminado correctamente."</b>. Si no encuentra el ID solicitado, presenta el mensaje <b>"no se encontró un libro con ese id."</b>. El código no limpia expresamente la última posición que queda libre y continúa el recorrido del ciclo después de procesar una coincidencia.</p>

### 🔎 Buscar libro

<p align="justify">La opción <b>4) buscar libro</b> permite localizar un libro mediante su ID. Primero, el programa comprueba si existen registros almacenados. Si no hay libros, muestra el mensaje <b>"no hay libros registrados."</b>. En caso contrario, solicita el identificador del libro y establece la variable lógica <b>encontrado</b> en <b>falso</b>. A continuación, utiliza un ciclo <b>para</b> para recorrer los identificadores desde la primera posición hasta <b>totalLibros</b>. Cuando encuentra una coincidencia, cambia la variable a <b>verdadero</b>, muestra el mensaje <b>"datos encontrados"</b> y presenta en una sola línea el ID, título, autor, género, cantidad, precio, editorial y estado del libro. Si termina el recorrido sin encontrar el identificador introducido, muestra el mensaje <b>"no se encontró un libro con ese id."</b>.</p>

### 📋 Listar libros

<p align="justify">La opción <b>5) listar libros</b> permite visualizar todos los libros registrados en el almacén. Antes de mostrar la información, el programa comprueba si <b>totalLibros</b> es igual a <b>0</b>. Si no existen registros, presenta el mensaje <b>"no hay libros registrados."</b>. Si hay libros almacenados, muestra el encabezado <b>"datos registrados"</b> y utiliza un ciclo <b>para</b> para recorrer las posiciones ocupadas de los ocho arreglos. Durante el recorrido, presenta el ID, título, autor, género, cantidad, precio, editorial y estado de cada libro en una sola línea. Esta operación permite consultar los registros existentes sin necesidad de buscar cada libro individualmente.</p>

### 📄 Ver detalles del libro

<p align="justify">La opción <b>6) ver detalles del libro</b> permite consultar de forma individual los datos de un libro específico. Primero, el programa comprueba si existen libros registrados. Si el almacén está vacío, muestra el mensaje <b>"no hay libros registrados."</b>. En caso contrario, solicita el ID del libro que se desea consultar e inicializa la variable <b>encontrado</b> en <b>falso</b>. Mediante un ciclo <b>para</b>, recorre los identificadores almacenados hasta encontrar una coincidencia. Cuando localiza el libro, cambia la variable a <b>verdadero</b>, muestra el encabezado <b>"detalles del libro"</b> y presenta individualmente el ID, título, autor, género, cantidad, precio, editorial y estado. Si el identificador no corresponde a ningún libro registrado, muestra el mensaje <b>"no se encontró un libro con ese id."</b>.</p>

### 🚪 Salir del menú principal

<p align="justify">La opción <b>7) salir</b> permite finalizar la ejecución del programa. Cuando el usuario selecciona esta opción, se muestra un mensaje de despedida. El menú principal está contenido en una estructura repetitiva <b>repetir ... hasta que</b>, cuya condición de salida es <b>opcion = 7</b>. Por lo tanto, cuando el usuario selecciona la opción 7, el ciclo termina y el programa finaliza correctamente. Sin embargo, el mensaje actual dice <b>"gracias por utilizar el almacen de juguetes."</b>, aunque el proyecto corresponde a un almacén de libros.</p>

<h2 align="center">🧠 Temas aplicados en el proyecto</h2>

### 📦 Variables

<p align="justify">En este proyecto se utilizan variables para controlar el menú, administrar la cantidad de libros registrados, recorrer los arreglos, identificar los libros que se desean editar, eliminar o consultar y comprobar si una búsqueda ha encontrado coincidencias. Cada variable cumple una función específica dentro de las operaciones del almacén.</p>

🔢 <b>Opcion:</b> Almacena la opción seleccionada por el usuario en el menú principal.

📊 <b>TotalLibros:</b> Controla la cantidad actual de libros registrados.

🔄 <b>I:</b> Funciona como contador en los ciclos <b>para</b> y permite recorrer los registros almacenados.

🔁 <b>J:</b> Controla el recorrido utilizado para desplazar los datos de los libros durante la eliminación.

🔎 <b>IdBuscar:</b> Almacena el identificador introducido por el usuario para localizar el libro que desea consultar, editar o eliminar.

🆔 <b>SiguienteID:</b> Genera los identificadores consecutivos de los libros registrados, comenzando en <b>1</b>.

✅ <b>Encontrado:</b> Variable lógica que indica si se ha localizado un libro con el ID solicitado.

### 🗃️ Arreglos

<p align="justify">El proyecto utiliza ocho arreglos para almacenar la información de los libros. Cada uno tiene una dimensión de <b>100 posiciones</b> y comparte los índices con los demás arreglos para mantener relacionados los datos de un mismo registro. Por ejemplo, la información del libro ubicado en la posición <b>1</b> se encuentra distribuida entre <b>id[1], libro[1], autor[1], genero[1], cantidad[1], precio[1], editorial[1] y estado[1]</b>. Esta organización permite recorrer, buscar, modificar, mostrar y eliminar registros utilizando la misma posición en cada arreglo.</p>

🆔 <b>Id[100]:</b> Almacena los identificadores numéricos de los libros.

📚 <b>Libro[100]:</b> Almacena los títulos de los libros.

✍️ <b>Autor[100]:</b> Almacena los nombres de los autores.

🏷️ <b>Genero[100]:</b> Almacena los géneros literarios.

📦 <b>Cantidad[100]:</b> Almacena las cantidades registradas.

💰 <b>Precio[100]:</b> Almacena los precios de los libros.

🏢 <b>Editorial[100]:</b> Almacena los nombres de las editoriales.

📋 <b>Estado[100]:</b> Almacena el estado registrado para cada libro.

### 🔀 Estructuras condicionales

<p align="justify">En este proyecto se utilizan las estructuras <b>si</b> y <b>sino</b> para comprobar si existen libros registrados antes de realizar determinadas operaciones, verificar si un ID coincide con alguno de los identificadores almacenados, controlar el resultado de las búsquedas y determinar si es necesario desplazar registros durante la eliminación. Estas condiciones permiten que el programa ejecute diferentes instrucciones según el estado de los registros y el resultado de cada comparación.</p>

### 🔄 Estructuras repetitivas

<p align="justify">El programa utiliza los ciclos <b>para</b> y <b>repetir ... hasta que</b>. Los ciclos <b>para</b> permiten recorrer los arreglos para mostrar, buscar, editar y consultar los libros registrados. También se emplean para desplazar los datos de los registros posteriores durante la eliminación. Por otro lado, el ciclo <b>repetir ... hasta que</b> mantiene activo el menú principal y permite ejecutar las diferentes operaciones hasta que el usuario selecciona la opción <b>7</b>.</p>

### 🎯 Estructura según

<p align="justify">La estructura <b>segun</b> evalúa el valor almacenado en la variable <b>opcion</b> y ejecuta el bloque de instrucciones correspondiente. Cada caso representa una operación del sistema: <b>registrar, editar, eliminar, buscar, listar, ver detalles o salir</b>. Además, el bloque <b>de otro modo</b> permite mostrar el mensaje <b>"opción no válida."</b> cuando el valor introducido no coincide con ninguna de las opciones definidas en el menú.</p>

### 🔢 Dimensionamiento de arreglos

<p align="justify">La instrucción <b>dimension</b> establece una capacidad de <b>100 posiciones</b> para cada uno de los ocho arreglos utilizados en el programa. La variable <b>totalLibros</b> controla cuántos registros se consideran ocupados y determina el límite de los recorridos en las operaciones que consultan los datos almacenados. Sin embargo, el programa no incorpora una condición que compruebe si se ha alcanzado la capacidad de los arreglos antes de registrar otro libro.</p>

### 🔄 Reorganización de registros

<p align="justify">Durante la eliminación de un libro, el programa comprueba si la posición del registro es anterior a la última posición ocupada mediante la condición <b>i &lt; totalLibros</b>. Si se cumple, utiliza un ciclo <b>para</b> que comienza en <b>i</b> y termina en <b>totalLibros - 1</b>. En cada repetición, copia los datos de la posición siguiente sobre la posición actual en los ocho arreglos. Después, disminuye <b>totalLibros</b> en uno. De esta manera, los registros posteriores pasan a ocupar las posiciones anteriores. El código no limpia expresamente los valores que quedan en la última posición liberada, pero dicha posición deja de formar parte del total de libros registrados.</p>

<h2 align="center">¿Cómo se implementaron las operaciones crud en el proyecto?</h2>

<p align="justify">Las operaciones <b>crud</b> se implementaron mediante las opciones del menú principal y permiten administrar los libros registrados. La operación <b>crear</b> corresponde a <b>registrar libro</b>, donde se asigna un ID y se almacenan los datos de un nuevo registro. La operación <b>leer</b> se realiza mediante <b>buscar libro, listar libros y ver detalles del libro</b>, que permiten consultar la información almacenada de distintas maneras. La operación <b>actualizar</b> corresponde a <b>editar libro</b>, donde se modifican los datos asociados a un identificador. Finalmente, la operación <b>eliminar</b> se realiza mediante <b>eliminar libro</b>, que retira el registro de la lista activa y reorganiza los datos posteriores. Estas operaciones utilizan variables, arreglos, condicionales y ciclos para gestionar la información durante la ejecución del programa.</p>

<h2 align="center">Diagrama de flujo del proyecto</h2>

<img src="./almacen_de_libros.png" alt="diagrama de flujo del almacén de libros" width="100%">

<h2 align="center">🛡️ Validaciones del programa</h2>

### 📭 No existen libros registrados

<p align="justify">Esta comprobación se utiliza en las opciones de <b>editar, eliminar, buscar, listar y ver detalles del libro</b>. El programa verifica si la variable <b>totalLibros</b> es igual a <b>0</b>. Si no existen registros, muestra el mensaje <b>"no hay libros registrados."</b> y no continúa con la operación solicitada. De esta manera, evita realizar esas operaciones cuando todavía no hay libros almacenados.</p>

### ❌ Libro no encontrado

<p align="justify">Esta comprobación se utiliza en las operaciones de <b>editar, eliminar, buscar y ver detalles del libro</b>. Antes de recorrer los identificadores, el programa inicializa la variable lógica <b>encontrado</b> con el valor <b>falso</b>. Si localiza una coincidencia con el ID introducido, cambia su valor a <b>verdadero</b> y ejecuta la operación correspondiente. Si finaliza el recorrido sin encontrar el identificador, muestra el mensaje <b>"no se encontró un libro con ese id."</b>.</p>

### ⚠️ Opción no válida

<p align="justify">La estructura <b>segun</b> contiene un bloque <b>de otro modo</b> que muestra el mensaje <b>"opción no válida."</b> cuando el usuario introduce un número que no corresponde a las opciones del menú principal. Esta comprobación permite informar al usuario de que debe seleccionar una opción disponible.</p>

### 🔢 Identificadores de los libros

<p align="justify">El programa utiliza la variable <b>siguienteID</b> para asignar identificadores consecutivos a los libros nuevos. Su valor inicial es <b>1</b> y aumenta en uno después de cada asignación. Aunque los identificadores se utilizan para localizar, editar, eliminar y consultar los registros, el código no valida previamente que el ID introducido exista ni impide expresamente que se registre un libro cuando se alcanza la dimensión de los arreglos.</p>

### ⚠️ Capacidad de los arreglos

<p align="justify">Los ocho arreglos tienen una dimensión de <b>100 posiciones</b>. Sin embargo, la opción de registro no incluye una condición que compruebe si <b>totalLibros</b> es menor que <b>100</b> antes de almacenar otro libro. Por este motivo, el código actual no cuenta con una validación explícita que impida superar la capacidad definida para los arreglos.</p>

<h2 align="center">🎯 Objetivo del proyecto</h2>

<p align="justify">El objetivo principal de este proyecto es fortalecer la <b>lógica de programación</b> mediante el desarrollo de un sistema de gestión de libros en <b>pseint</b>. A través de su construcción se aplican conocimientos sobre variables, arreglos, estructuras condicionales, ciclos repetitivos y estructuras de selección, integrándolos para resolver un problema de manera organizada. Además, el proyecto permite comprender cómo registrar, consultar, modificar y eliminar información en una aplicación de consola, cómo relacionar varios arreglos mediante índices comunes y cómo reorganizar los registros después de una eliminación. Estos conocimientos constituyen una base para desarrollar sistemas de gestión más completos utilizando otros lenguajes y tecnologías.</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:007ACC,100:5DADE2&height=110&section=footer&text=%C2%A9%202026%20%7C%20L%C3%B3gica%20de%20programaci%C3%B3n%20hecha%20en%20pseint%20%7C%20almac%C3%A9n%20de%20libros&fontSize=14&fontColor=FFFFFF&fontAlignY=87.5"/>