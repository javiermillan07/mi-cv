# Práctica 11 - Github
## Índice
2. Introducción a Git
3. Enunciado

## 2. Introducción a Git
### 2.1. Sistema de Control de versiones


## 3. Enunciado de la práctica
### 3.1. Preparar proyecto
* Copiamos la carpeta.
* Abrimos `index.html` y se puede visualizar.

### 3.2. Paso 1- Crear el repositorio
1. Abrir la terminal y navegar hasta la carpeta

    ```bash
    cd~/mi-cv
    ```
2. Inicializar el repositorio

    ```bash
    git init
    ```

3. Configurar correo y nombre (solo una vez por ordenador)

    ```bash
    git config user.name "Nombre Apellido"
    git config user.email "Correo electrónico"
    ```

4. Comprobar el estado del repositorio

    ```bash
    git status
    ```

    Aparecen los archivos como untracked porque aún no forman parte del historial.

5. Descargar imagen de `uifaces.co` y guardarla como `img/profile.jpg`.

6. Volver a ejecutar

    ```bash
    git status
    ```

    Ahora debería aparecer la imagen como untracked. 
    
    Sube la imagen y recarga `index.html` y aparecerá la imagen.


### 3.3. Paso 2- Personalizar CV y registrar cambios
Modificar la plantilla con los datos
* Nombre
* Bio
* Correo
* Opcional, secciones de formación y habilidades.

Hacer lo siguiente para subir los archivos (hazlo tantas veces como archivos subas y modifiques).
```bash
git add .
git commit -m "Cambios"
```

Puedes hacer los siguiente para ver el estado y los archivos que hay:
```bash
git status
git log
```


### 3.4. Checkpoint 1
Mostrárselo al profesor


### 3.5. Paso 3- Crear una rama para la funcionalidad experimental
1. Comprobar que estás en main/master

    ```bash
    git branch
    ```

2. Crear y cambiar a la rama feature/contacto

    ```bash
    git branch feature/contacto
    git checkout feature/contacto
    ```
    o también

    ```bash
    git checkout -b feature/contacto
    ```

### 3.6. Paso 4- Implementar botón Contáctame
* Elimina el párrafo con el enlace de correo visible.
* Añade un botón "Contáctame". Ejemplo:

    ```html
    <a class="btn-contact" href="mailto:millan.180538@e.unavarra.es">
        Contactame
    </a >
    ```

Luego, se suben los datos.


### 3.7. Paso 5- Volver a main y comprobar aislamiento
1. Cambia a main
    ```bash
    git checkout main
    ```

2. Al abrir `index.html` no debería aparecer el botón ya que main no ha adaptado los cambios de la prueba.

3. Consultar historial con gráfico de ramas:

    ```bash
    git log --oneline --graph --all
    ```

    feature/contacto tiene un commit que main no tiene.


### 3.8. Paso 6- Integrar la funcionalidad 
Si el botón funciona, integras los cambios en el main

1. Comprobar que estamos en el main/master:

    ```bash
    git checkout master
    ```

2. Fusionar las ramas:

    ```bach
    git merge feature/contacto
    ```

3. Al abrir `index.html` ahora debería aparecer el botón.

4. Consulta el historial final:

    ```bash
    git log --oneline --graph --all
    ```


### 3.9. Checkpoint 2
Mostrárselo al profesor.