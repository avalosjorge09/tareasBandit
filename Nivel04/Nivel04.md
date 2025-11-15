# Bandit Nivel 3 → Nivel 4

## 🔹 Objetivo
Localizar y leer la contraseña del usuario **bandit4**, la cual se encuentra en un archivo oculto dentro del directorio **inhere**.  
Este nivel introduce cómo encontrar archivos ocultos y cómo identificar cuál contiene la información correcta.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH en Windows)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit3  

### Comandos usados:
- `cd`
- `ls -la`
- `find`
- `file`
- `cat`
- `grep`
- **Redirección y pipes (`|`)**

---

## 🔹 Pasos ejecutados

1. Accedí como usuario **bandit3** con la contraseña del nivel anterior.

2. Entré al directorio correspondiente:

   ```bash
   cd inhere
   ```

3. En este nivel, los archivos están ocultos y no visibles con un simple `ls`.  
   El directorio contiene varios archivos ocultos con nombres poco evidentes.

4. Utilicé un comando que ejecuta `file` sobre cada archivo encontrado:

   ```bash
   find . -type f -exec file -i {} \;
   ```

5. Luego filtré la salida para mostrar únicamente aquellos archivos con contenido tipo **text/plain**:

   ```bash
   find . -type f -exec file -i {} \; | grep -i 'charset=us-ascii'
   ```

6. De esta forma identifiqué el archivo correcto (`./-file07`, según tu captura).

7. Finalmente, leí el contenido usando:

   ```bash
   cat ./-file07
   ```

8. El archivo mostró la contraseña del siguiente nivel.

---

## 🔹 Evidencia (capturas)

Las imágenes muestran:

- La entrada al directorio `inhere`.  
- El uso de `find` combinado con `file` y `grep`.  
- La identificación del archivo `./-file07`.  
- El uso de `cat` para leerlo.  
- La contraseña en texto plano.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- Los archivos ocultos no se ven con `ls`, por eso se usa `find`, que recorre todo el directorio.  
- El comando `file` analiza el tipo de contenido de cada archivo.  
- `grep` filtra únicamente los archivos que contienen texto ASCII (legible).  
- Una vez identificado el archivo correcto, `cat` permite visualizar su contenido.

Este método es ideal cuando no conoces ni el nombre del archivo ni su extensión.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 5:**  
`4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw`

---

## 🔹 Dificultades encontradas

- Muchas pistas falsas debido a archivos binarios o vacíos.  
- Algunos archivos tienen nombres inusuales o comienzan con guiones, requiriendo rutas explícitas como `./-file07`.  
- La salida de `file` puede ser extensa si hay muchos archivos.

---

## 🔹 Aprendizajes clave

- Cómo encontrar archivos ocultos usando `find`.  
- Cómo identificar contenido útil mediante `file` y filtros con `grep`.  
- Diferenciar entre contenido binario y texto legible.  
- Uso de pipes y ejecución masiva de comandos con `exec`.
