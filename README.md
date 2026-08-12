# Auditing and Hardening Linux User Credentials with John the Ripper

## Descripción
Este laboratorio práctico aborda el análisis, la auditoría y el fortalecimiento (*hardening*) de credenciales en un entorno Linux (Ubuntu). Se simula un escenario de auditoría interna de contraseñas utilizando **John the Ripper** para identificar credenciales débiles y vulnerables a ataques de diccionario o reglas. Posteriormente, se aplica una técnica de mitigación actualizando las contraseñas a combinaciones de alta entropía y re-evaluando la postura de seguridad del sistema.

---

## Objetivos
* Consolidar información de autenticación local mediante la combinación de archivos del sistema (`/etc/passwd` y `/etc/shadow`).
* Ejecutar un ataque por diccionario con mutaciones para identificar contraseñas inseguras.
* Analizar el impacto de las políticas de contraseñas débiles en la seguridad del sistema.
* Aplicar medidas remediadoras de *hardening* incrementando la entropía de las credenciales.
* Validar la efectividad de las contraseñas robustas contra herramientas automatizadas de cracking offline.

---

## Tecnologías Utilizadas
* **Sistema Operativo:** Linux (Ubuntu / CSE-LABVM)
* **Herramientas de Auditoría:** John the Ripper (`john`)
* **Utilidades del Sistema:** `unshadow`, `passwd`, `sudo`
* **Archivos Críticos de Autenticación:** `/etc/passwd`, `/etc/shadow`

---

## Desarrollo Paso a Paso

### Paso 1: Unshadowing y Preparación del Entorno
En los sistemas GNU/Linux modernos, las cuentas de usuario y sus metadatos residen en `/etc/passwd` (lectura pública), mientras que los hashes cifrados de las contraseñas se almacenan con acceso restringido en `/etc/shadow`.

Para que una herramienta de auditoría offline pueda procesar la información, se utiliza el binario `unshadow`. Este une la estructura de ambos archivos en un único archivo de trabajo (`mypasswd`).

` ` `bash
cd ~/Downloads/john/run
sudo ./unshadow /etc/passwd /etc/shadow > mypasswd
./john --show mypasswd
` ` `

* **Explicación técnica:** `sudo` es necesario para leer `/etc/shadow`. La redirección `>` vuelca la salida combinada en `mypasswd`.
* **Verificación:** Al ejecutar `./john --show mypasswd`, el sistema confirma la presencia de 7 hashes almacenados sin descifrar.

#### Evidencia
![Estado Inicial Unshadow](images/01-unshadow-y-estado-inicial.png)

---

### Paso 2: Auditoría de Contraseñas (Ataque de Diccionario y Reglas)
Se ejecuta John the Ripper especificando una lista de palabras común (`password.lst`) y activando la bandera de reglas (`--rules`) para probar variaciones típicas (números al final, sufijos, mayúsculas).

` ` `bash
./john --wordlist=password.lst --rules mypasswd --format=crypt
./john --show mypasswd
` ` `

* **Explicación técnica:** El motor de John aplica la función hash correspondiente a cada entrada del diccionario más sus reglas y compara los resultados directamente contra los hashes de `mypasswd`.
* **Resultado:** Todas las contraseñas débiles fueron rotas en segundos debido a su baja entropía y presencia en listas conocidas.

#### Evidencia
![Cracking Exitoso](images/02-cracking-exitoso.png)

---

### Paso 3: Remediación y Hardening de Credenciales
Identificada la vulnerabilidad, se procede a cambiar la contraseña del usuario `Eric` por una credencial de mayor longitud y complejidad (incluyendo números, letras mayúsculas, minúsculas y símbolos).

` ` `bash
sudo passwd Eric
` ` `

* **Explicación técnica:** El comando `passwd` actualiza el hash guardado en `/etc/shadow` utilizando un algoritmo de hashing moderno y una sal (*salt*) aleatoria única.

#### Evidencia
![Cambio de Contraseña](images/03-cambio-password-eric.png)

---

### Paso 4: Re-evaluación y Prueba de Resistencia
Para comprobar si la remediación fue efectiva, se regenera el archivo `mypasswd` con el nuevo hash de Eric y se vuelve a lanzar el proceso de cracking.

` ` `bash
sudo ./unshadow /etc/passwd /etc/shadow > mypasswd
./john --wordlist=password.lst --rules mypasswd --format=crypt
./john --show mypasswd
` ` `

* **Explicación técnica:** John no encuentra coincidencia en la lista de palabras ni en las mutaciones por reglas. Tras abortar el proceso (`Ctrl + C`), la verificación confirma que la credencial de Eric permanece protegida (**6 hashes descifrados, 1 restante**).

#### Evidencia
![Resistencia de la Contraseña](images/04-fallo-de-cracking-resistencia.png)

---

## Resumen de Comandos Utilizados

| Comando | Función / Propósito |
| :--- | :--- |
| `cd ~/Downloads/john/run` | Navega al directorio donde residen los binarios de John the Ripper. |
| `sudo ./unshadow /etc/passwd /etc/shadow > mypasswd` | Combina los usuarios y hashes en un archivo legible por la herramienta. |
| `./john --show mypasswd` | Muestra los hashes que ya han sido descifrados dentro del archivo objetivo. |
| `./john --wordlist=... --rules ...` | Inicia el proceso de cracking offline mediante diccionario y mutación de reglas. |
| `sudo passwd <usuario>` | Cambia la contraseña del usuario especificado en el sistema. |

---

## Verificaciones Realizadas
1. **Verificación de captura de hashes:** Confirmada la lectura correcta de 7 cuentas en el archivo `mypasswd`.
2. **Verificación de vulnerabilidad:** Confirmado el compromiso de 7 de 7 credenciales al usar contraseñas por defecto o cortas.
3. **Verificación de mitigación:** Confirmado que la contraseña compleja de Eric resistió el ataque de diccionario por reglas, reduciendo las credenciales comprometidas a 6 de 7.

---

## Conceptos Aprendidos
* **Estructura de Seguridad en Linux:** Separación entre identificadores (`/etc/passwd`) y hashes secretos (`/etc/shadow`).
* **Mecanismos de Hashing y Salts:** Importancia del salado (*salts*) para prevenir ataques precomputados (como Rainbow Tables).
* **Vectores de Ataque Offline:** Funcionamiento de la auditoría de contraseñas por fuerza bruta y diccionario.
* **Gestión de Entropía:** Cómo la longitud y variaciones en una clave incrementan de manera exponencial la dificultad computacional para ser descifrada.

---

## Posibles Mejoras
* **Implementación de PAM (`pam_pwquality`):** Configurar módulos en Linux para exigir de manera imperativa una longitud mínima de 12 a 16 caracteres y mezcla de tipos de caracteres al momento del cambio de clave.
* **Política de Bloqueo de Cuentas:** Configurar `pam_faillock` para prevenir ataques en línea (*online brute-force*).
* **Implementación de Autenticación por Llaves SSH:** Eliminar por completo el uso de contraseñas para accesos remotos en favor de pares de claves RSA/Ed25519.

---

## Conclusión
Este laboratorio demuestra en la práctica cómo la falta de políticas estrictas de contraseñas permite a un atacante con acceso a los hashes comprometer cuentas en segundos. La implementación de credenciales robustas y de alta entropía es la primera línea de defensa para neutralizar los ataques automatizados de auditoría offline.
