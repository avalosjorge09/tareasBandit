# Bandit Level 16 → Level 17

## a) Título / identificación del nivel
**Bandit Level 16 → Level 17**  
OverTheWire – Wargame: Bandit

## b) Objetivo del nivel
El objetivo es obtener las credenciales del usuario **bandit17**. Para ello, debe enviarse la contraseña del nivel actual (bandit16) a un servicio escuchando en **localhost** en algún puerto entre **31000 y 32000**. Solo un puerto validará la contraseña mediante **TLS/SSL** y devolverá las credenciales necesarias para acceder al siguiente nivel.

## c) Herramientas utilizadas
- nmap  
- openssl s_client  
- nc / netcat  
- ssh  
- nano  
- chmod  
- cat  
- timeout, sed, echo  

## d) Pasos realizados

### 1. Escaneo de puertos
```
nmap -p 31000-32000 -sV localhost
```

Puertos relevantes:
```
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
```

### 2. Conexión TLS al puerto 31790
```
openssl s_client -connect localhost:31790
```

Al enviar la contraseña correcta:
```
Correct!
-----BEGIN RSA PRIVATE KEY-----
...clave...
-----END RSA PRIVATE KEY-----
```

### 3. Guardar la clave privada
```
nano bandit17_key
chmod 600 bandit17_key
```

### 4. Acceso al siguiente nivel
```
ssh -i bandit17_key bandit17@localhost -p 2220
```

### 5. Obtener la contraseña del siguiente nivel
```
cat /etc/bandit_pass/bandit17
```

Resultado:
```
EReVavePLFHtFlFsjn3hyzMlvSuSAcRD
```

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)
![captura](img/image1.png)
![captura](img/image2.png)
![captura](img/image3.png)

## f) Explicación técnica
El escaneo revela puertos SSL. `openssl s_client` permite enviar la contraseña al servidor TLS, que devuelve la clave privada RSA del siguiente nivel. SSH acepta esta clave si tiene permisos correctos, permitiendo acceder como bandit17 y leer su contraseña.

## g) Contraseña obtenida
```
EReVavePLFHtFlFsjn3hyzMlvSuSAcRD
```

## h) Dificultades encontradas
- Tiempo en escaneo con `-sV`
- openssl no muestra texto ingresado
- Cuidado al copiar la clave privada
- Permisos estrictos necesarios para SSH

## i) Aprendizajes
- Escaneo de puertos
- Identificación de servicios TLS
- Autenticación SSH con clave RSA
- Seguridad de archivos con chmod 600
