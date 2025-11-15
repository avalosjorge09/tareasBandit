# Bandit Nivel 1 → Nivel 2

## 🔹 Objetivo
El objetivo de este nivel es encontrar la contraseña del usuario **bandit2** dentro de un archivo llamado `-` (sí, un guion), ubicado en el directorio home del usuario **bandit1**.

Este nivel enseña cómo manipular archivos cuyo nombre comienza con caracteres especiales, como el guion `-`, que normalmente se interpreta como opción de comandos en Linux.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH en Windows)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit1  

### Comandos principales:
- `ls -la`
- `cat ./-`

---

## 🔹 Pasos ejecutados

1. Inicié sesión con el usuario **bandit1** usando la contraseña obtenida en el nivel anterior.

2. Listé el contenido del directorio home con:

   ```bash
   ls -la
   ```

   Esto mostró un archivo cuyo nombre es simplemente `-`.

3. Debido a que los archivos cuyo nombre empieza con `-` pueden ser tratados como opciones del comando, utilicé una ruta explícita para evitar interpretaciones erróneas:

   ```bash
   cat ./-
   ```

4. El comando leyó correctamente el archivo y mostró la contraseña del nivel 2.

---

## 🔹 Evidencia (capturas)

Las capturas muestran:

- El listado `ls -la` donde aparece el archivo `-`.  
- La ejecución de `cat ./-`.  
- La contraseña revelada en la terminal.  



## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

Cuando un archivo comienza con un guion, Linux lo interpreta como un argumento u opción del comando.  
Por ejemplo:  
`cat -` hace que `cat` espere entrada estándar en lugar de leer un archivo.

Para evitarlo, se especifica la ruta:

```bash
./-
```

Lo que indica explícitamente que se trata de un archivo en el directorio actual y no una opción del comando.  
Así, `cat` recibe una ruta válida y muestra correctamente el contenido.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 2:**  
`263JGJPfgU6LtdEvgfWU1XP5yac29mFx`

---

## 🔹 Dificultades encontradas

- Ninguna dificultad mayor.  
- Solo comprender cómo trabajar con archivos cuyo nombre inicia con `-`.  
- Es común intentar `cat -`, lo cual produce un comportamiento diferente e inesperado.

---

## 🔹 Aprendizajes clave

- Manipular archivos con nombres "problemáticos" usando rutas relativas.
- Uso del prefijo `./` para referirse explícitamente a un archivo del directorio actual.
- Reforzar el uso de `ls -la` para identificar archivos ocultos o con nombres inusuales.
