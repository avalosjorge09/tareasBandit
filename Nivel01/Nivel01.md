# Bandit Nivel 0 → Nivel 1

## 🔹 Objetivo
El objetivo de este nivel es encontrar la contraseña del usuario **bandit1** dentro del archivo `readme`, ubicado en el directorio home del usuario **bandit0**.  
Esta contraseña permitirá iniciar sesión en el siguiente nivel del juego usando **SSH**.

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH en Windows)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit0  

### Comandos principales:
- `ls`
- `cat`

## 🔹 Pasos ejecutados

1. Inicié sesión en el servidor usando PuTTY con las credenciales del nivel 0:  
   - **Usuario:** bandit0  
   - **Contraseña:** bandit0  

2. Una vez dentro, ejecuté el comando:

   ```bash
   ls -la
   ```

3. Observé que existe un archivo llamado **readme** dentro del directorio home.

4. Utilicé el comando:

   ```bash
   cat readme
   ```

5. El archivo contenía la contraseña necesaria para acceder al siguiente nivel.

## 🔹 Evidencia (capturas)
- La conexión SSH al servidor.  
- La ejecución del comando `ls -la` mostrando el archivo **readme**.  
- El uso de `cat readme` mostrando la contraseña.

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---


## 🔹 Por qué funciona
El archivo **readme** es colocado por OverTheWire como mecanismo básico para enseñar navegación y lectura de archivos en Linux.

- `ls -la` muestra todos los archivos del directorio.
- `cat readme` permite visualizar el contenido del archivo que contiene la contraseña.

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 2:**  
`263JGJPfgU6LtdEvgfWU1XP5yac29mFx`

## 🔹 Dificultades encontradas
- Ninguna dificultad técnica.  
- Solo asegurarse de escribir correctamente los comandos y no confundir el host del servidor.

## 🔹 Aprendizajes clave
- Interpretar la estructura de archivos en Linux.  
- Usar `ls -la` para ver archivos ocultos.  
- Usar `cat` para leer archivos.  
- Confirmar permisos del sistema.
