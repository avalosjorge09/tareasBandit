# Bandit Nivel 15 → Nivel 16

## 🔹 Objetivo del nivel
Obtener la contraseña del usuario **bandit16**, enviando la contraseña del nivel actual al servicio SSL/TLS que escucha en el **puerto 30001** de `localhost`.

Este nivel enseña:
- Conexión a puertos cifrados
- Uso de `openssl s_client`
- Envío de datos mediante pipes (`|`)

---

## 🔹 Herramientas utilizadas
- **PuTTY**
- **OpenSSL (`openssl s_client`)**
- Pipes (`|`)
- Conocimientos de:
  - Puertos TCP cifrados
  - Certificados self‑signed

Comandos sugeridos:
```
ssh, telnet, nc, ncat, socat, openssl, s_client, nmap, netstat, ss
```

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit15**.
2. Leí la contraseña del nivel:

```bash
cat /etc/bandit_pass/bandit15
```

3. Envié la contraseña al puerto 30001 mediante SSL:

```bash
cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
```

4. La salida mostró advertencias normales debido a un certificado self‑signed:

```
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN = SnakeOil
```

5. Finalmente, el servidor respondió:

```
Correct!
kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona
- El puerto **30001** acepta únicamente conexiones TLS/SSL.
- `openssl s_client` actúa como un cliente SSL interactivo.
- El pipe envía directamente la contraseña como entrada del servicio.
- Aunque el certificado es self‑signed, la conexión continúa sin problemas.
- Tras validar la contraseña, el servidor devuelve la contraseña del nivel siguiente.

---

## 🔹 Password obtenida para el siguiente nivel

📜 **Contraseña del Nivel 16:**  
`kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx`

---

## 🔹 Dificultades encontradas
- Mensajes de validación de certificados que pueden confundirte.
- La salida de OpenSSL sin `-quiet` es muy extensa.
- Importante recordar enviar la contraseña correcta mediante pipe.

---

## 🔹 Aprendizajes clave
- Cómo conectarse manualmente a servicios SSL.
- Interpretación de certificados self‑signed.
- Uso práctico de OpenSSL para debugging.
- Comunicación segura entre procesos usando TLS.
