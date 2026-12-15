# H1 · Entorno de desarrollo — qué aprendí

**Qué aprender:** en empresa no se instala "lo último", sino una versión con soporte y madura (LTS en Java y Node; en Python, una versión ya probada por las librerías), y se mantiene al día con parches de seguridad. Cada proyecto aísla sus herramientas (venv en Python, wrapper `./mvnw` en Maven) para no depender de lo que tenga instalado la máquina.

## Preguntas tipo entrevista

**1. ¿Por qué Python 3.14 y no 3.15, si la 3.15 es más nueva?**
La 3.15 salió en octubre de 2026 y varias librerías (FastAPI, aiokafka, ReportLab) tardan meses en soportar una versión nueva. La 3.14 lleva 11 versiones de mantenimiento: es estable y compatible. Ojo: Python no tiene versiones LTS; cada versión recibe unos 5 años de soporte (2 de correcciones + 3 solo de seguridad), así que la 3.14 se eligió por compatibilidad, no por tener más soporte. Con Node pasa igual: se usa la LTS activa (26), no una versión en fase Alpha.

**2. ¿Qué pasó exactamente al correr `docker run --rm hello-world`?**
El cliente `docker` le pidió al motor (daemon) que ejecute la imagen `hello-world`. Como no estaba en local, el motor la descargó de Docker Hub (versión arm64 para el M5), creó un contenedor a partir de ella, el contenedor imprimió el mensaje y terminó, y `--rm` lo borró. Imagen = el molde; contenedor = lo que se crea con el molde y se ejecuta.
