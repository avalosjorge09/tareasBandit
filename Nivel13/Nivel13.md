# Bandit Nivel 13 → Nivel 14

## 🔹 Objetivo del nivel
El archivo con la contraseña del siguiente nivel se encuentra en:

```
/etc/bandit_pass/bandit14
```

Solo puede ser leído por el **usuario bandit14**.  
En este nivel no se entrega la contraseña directamente; en su lugar se proporciona una **clave privada SSH** para autenticarse como bandit14.

---

## 🔹 Herramientas utilizadas
- **PuTTY**
- Terminal SSH
- Comandos:
  - `ssh -i`
  - `chmod`
  - `cat`
  - `ls`

Conceptos aplicados:
- Permisos de archivos (`chmod 600`)
- Autenticación mediante clave privada SSH
- Acceso a archivos protegidos

---

## 🔹 Pasos ejecutados

1. Revisé el contenido del directorio de bandit13:

   ```bash
   ls
   ```

   Encontré:

   ```
   sshkey.private
   ```

2. Ajusté los permisos de la clave privada (SSH no permite claves demasiado abiertas):

   ```bash
   chmod 600 sshkey.private
   ```

3. Usé la clave para conectarme como bandit14:

   ```bash
   ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
   ```

4. Ya como bandit14, leí el archivo protegido:

   ```bash
   cat /etc/bandit_pass/bandit14
   ```

   Obtuve la contraseña del nivel 14 → 15.

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona la solución
- `/etc/bandit_pass/bandit14` solo puede ser leído por el usuario bandit14.  
- Se entrega una **clave privada SSH válida** para autenticar como ese usuario.  
- SSH exige permisos estrictos (`chmod 600`) en la clave privada.  
- Una vez autenticado como bandit14 mediante:

  ```bash
  ssh -i sshkey.private bandit14@...
  ```

  es posible leer libremente su archivo de contraseña.

Este nivel enseña el uso correcto de claves SSH y la importancia de la seguridad en permisos.

---

## 🔹 Password obtenida para el siguiente nivel

📜 **Contraseña del Nivel 14:**  
`MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS`

---

## 🔹 Dificultades encontradas
- Error común:

  ```
  Permissions 0644 for 'sshkey.private' are too open
  ```

  Solucionado usando `chmod 600`.

- Nivel basado en llaves, no contraseñas.

---

## 🔹 Aprendizajes / Reflexiones
- Funcionamiento interno de la autenticación SSH mediante llaves.  
- Importancia de mantener permisos estrictos en archivos sensibles.  
- Uso práctico de `ssh -i` para iniciar sesión sin contraseña.  
- Acceso a archivos protegidos una vez autenticado como el usuario adecuado.
