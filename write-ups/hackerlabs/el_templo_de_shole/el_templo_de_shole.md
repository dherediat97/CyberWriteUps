<img height=300 width=300 src="https://raw.githubusercontent.com/dherediat97/CyberWriteUps/main/img/hackerlabs/el_templo_de_shole.png">

# Resolución del CTF

| Propiedad | Valor |
|---	|---	|
| Máquina        | El Templo de Shole    |
| Entorno        | OVA Linux      |
| Dificultad     | Avanzado   |
| Fecha          | 05/12/2025     |
| Tipo           | Seguridad Ofensiva        |
| Autor | cd4cwj      |


### El creador nos comenta sobre el CVE(CVE-2026-123158) ya mostrado, hagamos un escaneo simple con nmap.
![image-1](img/1.png)
### Intentamos iniciar sesión
![image-2](img/2.png)
### Forzamos con esta cadena para que nos deje iniciar sesión
![image-3](img/3.png)
### Se puede ver el contenido del directorio home del usuario shole, a la vez que se puede ver también una imagen exageradamente grande. Descubramos si tiene metadadatos o archivos metidos en la misma imagen.
![image-4](img/4.png)
### Hacemos una reverse shell de esa imagen
![image-5](img/5.png)
### Lo pasamos usando busybox
![image-6](img/6.png)
### Vemos que contiene con stegseek, y nos devuelve un txt codificado encima de la imagen.
![image-7](img/7.png)
### Nos da credenciales de acceso con otro puerto que habia dentro del host.
![image-8](img/8.png)
### Redirigimos localmente y nos conectamos al puerto indicado en la nota anterior.
![image-9](img/9.png)
### Nos conectamos al usuario indicado.
![image-10](img/10.png)
### Vemos que esta la flag ahí. Y otra foto, repitamos el proceso. 
![image-11](img/11.png)
### Nos pasamos la foto con busybox nc a nuestra kali
![image-12](img/12.png)
### Nos llega la imagen
![image-13](img/13.png)
### Vemos lo que contiene
![image-14](img/14.png)
### Y de nuevo, nuevas credenciales ocultas y procedemos a conectarnos al root con dichas credenciales.
![image-15](img/15.png)
### Aqui se puede ver la flag de root

![gif](https://static.klipy.com/ii/e293a233a303a98e471f78d04e13a1b0/15/13/wIoxUt7v.webp)

# ¡Buen trabajo, CTF Completado!