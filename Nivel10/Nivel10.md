# Bandit Nivel 9 → Nivel 10

## 🔹 Objetivo
La contraseña del usuario **bandit10** está almacenada en el archivo `data.txt`.  
El archivo contiene pocas cadenas legibles y la contraseña aparece después de varios caracteres `=`.  
Este nivel enseña a identificar texto oculto y a **decodificar Base64**.

---

## 🔹 Herramientas utilizadas
- **PuTTY**
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit9  

### Comandos utilizados:
- `file`
- `base64 -d`
- `xxd`
- `sed`
- `grep`
- Redirecciones (`>/dev/null`)
- Uso del directorio `/tmp` para archivos temporales

---

## 🔹 Pasos ejecutados

1. Accedí como **bandit9** usando la contraseña del nivel anterior.

2. Verifiqué la información del archivo:

   ```bash
   ls -l data.txt
   ```

3. Revisé el tipo de contenido:

   ```bash
   file data.txt
   ```

   Aunque aparece como ASCII text, está ofuscado.

4. Intenté decodificarlo con Base64:

   ```bash
   base64 -d data.txt > decoded 2>/dev/null
   ```

   Pero obtuve:

   ```
   -bash: decoded: Permission denied
   ```

5. Entonces utilicé un directorio con permisos de escritura:

   ```bash
   base64 -d data.txt > /tmp/decoded 2>/dev/null
   ```

6. Verifiqué el archivo decodificado:

   ```bash
   ls -l /tmp/decoded
   ```

7. Inspeccioné el contenido con `xxd`:

   ```bash
   xxd -l 12 -p data.txt
   ```

8. Finalmente extraje la contraseña:

   ```bash
   base64 -d data.txt | sed -n '1,200p'
   ```

   Resultado:

   ```
   The password is dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
   ```

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- `data.txt` contiene datos codificados en **Base64**.  
- `base64 -d` permite decodificar el contenido.  
- El directorio home tiene permisos restringidos; por eso debe usarse `/tmp`.  
- `sed` facilita mostrar solo las primeras líneas donde aparece la contraseña.  
- Tras decodificación, el contenido revela el texto limpio con la contraseña.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 11:**  
`dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr`

---

## 🔹 Dificultades encontradas

- Falta de permisos para crear archivos en el directorio actual.  
- El archivo parecía texto ASCII, pero estaba Base64-encoded.  
- Presencia de caracteres basura.  
- Uso obligatorio del directorio `/tmp`.

---

## 🔹 Aprendizajes clave

- Cómo identificar contenido Base64 con `file` y patrones.  
- Uso de `/tmp` para tareas con permisos limitados.  
- Decodificación con `base64 -d`.  
- Uso de `xxd` para inspección en hex y ASCII.  
