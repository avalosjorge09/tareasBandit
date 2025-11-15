# Bandit Nivel 14 → Nivel 15

## 🔹 Objetivo del nivel
Obtener la contraseña del usuario **bandit15**, enviando la contraseña del nivel actual al servicio que escucha en el **puerto 30000** del **localhost** del servidor.

Este nivel enseña:
- Comunicación básica con puertos TCP  
- Uso de netcat (`nc`)  
- Envío de datos a un servicio y lectura de su respuesta  
- Uso de pipes (`|`)

---

## 🔹 Herramientas utilizadas
- **PuTTY** (SSH)
- **Netcat (nc)**
- Conocimientos de:
  - Puertos de red
  - localhost (127.0.0.1)
  - Pipes (`|`)

**Comandos sugeridos por el nivel:**
```
ssh, telnet, nc, openssl, s_client, nmap
```

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit14** usando la clave privada del nivel anterior.

2. Leí la contraseña del nivel actual:

```bash
cat /etc/bandit_pass/bandit14
```

3. Envié la contraseña al servicio en el puerto **30000**:

```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

4. El servidor respondió:

```
Correct!
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
```

Esa cadena es la contraseña del nivel 15.

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona
- El puerto **30000** ejecuta un servicio que valida la contraseña del nivel actual.  
- `nc` permite enviar texto a un puerto TCP.  
- El pipe (`|`) conecta la salida del comando `cat` a la entrada de `nc`.  
- Si la contraseña enviada es correcta, el servicio devuelve la contraseña del nivel siguiente.

Este nivel introduce conceptos esenciales de comunicación en red y servicios locales.

---

## 🔹 Password obtenida para el siguiente nivel

📜 **Contraseña Nivel 15:**  
`8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo`

---

## 🔹 Dificultades encontradas
- Recordar que el comando debe ejecutarse **dentro del servidor**, no desde la máquina local.
- Sintaxis correcta del pipe con `nc`.
- Entender que la contraseña no debe escribirse manualmente sino leerse del archivo seguro.

---

## 🔹 Aprendizajes clave
- Enviar datos mediante TCP usando `nc`.
- Comprender la utilidad del pipe para conectar comandos.
- Cómo operan servicios locales en puertos específicos.
- Aplicación práctica de redes básicas en Linux.
