# Bandit Nivel 0 → Nivel 1

## 🔹 Objetivo
Conectarse al servidor remoto del juego **Bandit** usando el protocolo **SSH** para acceder con el usuario inicial `bandit0`.  
El propósito es familiarizarse con la conexión segura por terminal y preparar el entorno para los siguientes niveles.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH para Windows)  
- **Servidor remoto:** `bandit0.labs.overthewire.org`  
- **Puerto:** `2220`  
- **Usuario:** `bandit0`  
- **Contraseña:** `bandit0`  
- **Comando principal:** `ssh`

---

## 🔹 Pasos ejecutados
1. Abrí el programa **PuTTY** en Windows.  
2. En la sección *Session* configuré los siguientes datos:  
   - **Host Name:** `bandit.labs.overthewire.org`  
   - **Port:** `2220`  
   - **Connection Type:** `SSH`  
3. Guardé la sesión con el nombre **Bandit0** y presioné **Open**.  
4. En la terminal que se abrió ingresé:
    login as: bandit0

5. Cuando pidió la contraseña, escribí `bandit0` y presioné **Enter**.  
6. Apareció el mensaje de bienvenida de **OverTheWire: Bandit** y el prompt:
    bandit0@bandit:~$

   indicando que la conexión SSH fue exitosa.  
7. Leí el archivo de bienvenida que explica cómo acceder al siguiente nivel.

---

## 🔹 Evidencia (resultado de la sesión)

![Conexión exitosa con PuTTY](img/img-0.png)

---

## 🔹 Por qué funciona
El comando SSH crea una conexión segura entre mi computadora (cliente) y el servidor remoto del juego.  
Al usar el puerto 2220 y las credenciales correctas (`bandit0` / `bandit0`), el servidor valida mi identidad y me otorga acceso a la cuenta `bandit0`, permitiéndome continuar con el Nivel 1.

---

## 🔹 Password obtenido para el siguiente nivel
📜 **Contraseña del nivel 1:** *(se obtiene leyendo el archivo `readme` dentro del servidor; este será el primer paso del Nivel 1)*
ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If


---

## 🔹 Dificultades encontradas
- Ninguna técnica mayor. Solo asegurarme de escribir correctamente el host, puerto y usuario.  
- Noté que PuTTY no muestra los caracteres al escribir la contraseña (es normal).

---

## 🔹 Aprendizajes clave
- Cómo establecer una conexión SSH a un puerto no estándar.  
- Identificar el prompt de sesión remoto (`bandit0@bandit:~$`).  
- Reconocer que en este tipo de retos cada conexión se hace con las credenciales del nivel anterior.
