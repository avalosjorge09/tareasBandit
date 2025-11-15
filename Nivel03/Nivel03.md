# Bandit Nivel 2 → Nivel 3

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit3** dentro de un archivo llamado:

`spaces in this filename`

El archivo se encuentra dentro del directorio home del usuario **bandit2**.  
Este nivel enseña cómo trabajar con archivos cuyos nombres contienen espacios.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH en Windows)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit2  

### Comandos utilizados:
- `ls -la`
- `cd`
- `cat`
- Escapado de caracteres: `\`

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit2** utilizando la contraseña del nivel anterior.

2. Utilicé:

   ```bash
   ls
   ```

   para ver qué archivos o carpetas había en el directorio.  
   Encontré un directorio llamado **inhere**.

3. Entré en el directorio con:

   ```bash
   cd inhere
   ```

4. Volví a listar los archivos:

   ```bash
   ls -la
   ```

   Allí encontré un archivo con un nombre largo y con espacios.

5. Para poder leer este archivo, utilicé escapes (`\`) para indicar a Bash que cada espacio forma parte del nombre:

   ```bash
   cat ./...Hiding\ From\ You
   ```

   *(Coincide con la captura que compartiste)*

6. El archivo mostró la contraseña del nivel 3.

---

## 🔹 Evidencia (capturas)

Las capturas muestran:

- El cambio al directorio `inhere`.  
- El listado `ls -la` donde aparece el archivo con espacios.  
- El uso de `cat ...Hiding\ From\ You`.  
- La contraseña en texto plano.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

Cuando un nombre de archivo contiene espacios, Bash interpreta cada espacio como un separador de argumentos.

Ejemplo incorrecto:

```
cat spaces in this filename
```

Bash lo interpretaría como **cuatro argumentos**, no un solo nombre.

Al usar escapes:

```bash
cat spaces\ in\ this\ filename
```

indicamos explícitamente que los espacios forman parte del nombre.  
Así, `cat` puede procesarlo como un único archivo y mostrar su contenido.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 4:**  
`2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`

---

## 🔹 Dificultades encontradas

- Recordar cómo escapar espacios en nombres de archivo.
- También se pueden usar comillas `" "` o tab-completion, pero `\` es lo más directo.

---

## 🔹 Aprendizajes clave

- Cómo manejar archivos con nombres que contienen espacios usando escapes.  
- Refuerzo del uso de `ls -la` para identificar archivos y permisos.  
- Comprender cómo Bash agrupa y separa argumentos.
