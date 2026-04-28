# Resolucion-Maquina-Glamour-Beauty-Salon
Maquina de la plataforma www.whoami-labs.com

Iniciamos la maquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 212415" src="https://github.com/user-attachments/assets/29ea1208-b8a3-458a-9753-b30b7a076152" />

# Reconocimiento

Ya con la maquina iniciada procedi a ejecutar un escaneo de puertos utilizando la herramienta nmap

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 213656" src="https://github.com/user-attachments/assets/d4c29d11-1ff0-4059-ba9f-264a6b4de0fd" />

Esta maquina poseia el puerto #21 y el puerto #80 abiertos por lo que fui a un navegado a ver que podia encontrar importante

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 213739" src="https://github.com/user-attachments/assets/39365bc4-ba25-42cf-9d7d-1c2bba397d3e" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 213751" src="https://github.com/user-attachments/assets/21f4005d-f538-4662-9ec1-326ad10437ae" />

Como vi que podia ingresar por ftp procedi a hacerlo a ver que encontraba, y habia un archivo llamad gastos_noviembre.txt

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 214519" src="https://github.com/user-attachments/assets/6a78cbec-7692-41d3-bfef-1283657c5c7e" />

Lo descargue y lo abri para ver que contenia, dentro del mismo contenia algunos nombres de usuarios los cuales solo ellos podian ingrear al sistema

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 214758" src="https://github.com/user-attachments/assets/d7e6c7b6-2508-47a9-b704-4717f779d796" />

Luego hice un fuzzing utilizando la herramienta feroxbuster donde encontre algunos dominios y subdominios

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 215440" src="https://github.com/user-attachments/assets/e4ad4d44-d6b2-48de-a15a-6e9451331e43" />

Y dentro de uno de los link encontrados pude ver un acceso de login 

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 215620" src="https://github.com/user-attachments/assets/3e47bb64-57db-4ba5-9f80-2c249729d659" />

En vista de que este archivo era para ingreso al sistema y el mismo se d en php procedimos a crear un directorio con algunos nombres y palabras encontradas dentro de la pagina, los cuales utilizaremos para hacer un ataque de fuerza bruta al sitio en busqueda de obtener las credenciales para ingresar al sistema

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 223446" src="https://github.com/user-attachments/assets/2c42ebdb-e17a-4a64-b44e-12bbf5f8e96a" />

Procedi a realizar el ataque de fuerza bruta y obtuve las credenciales

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230512" src="https://github.com/user-attachments/assets/67f94590-2d78-4769-b5f8-140d57479fbc" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230521" src="https://github.com/user-attachments/assets/3a1cafa2-565d-4669-9e11-ee5f620f16f4" />

Ingresamos al sistema y el mmismo nos permitia ingresar un archivo

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230625" src="https://github.com/user-attachments/assets/9bfead1e-2c51-4d2c-8bd1-be65804687b0" />

# Explotación

Ingrese el archivo php-reverse-shell que viene por default en kali linux

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230640" src="https://github.com/user-attachments/assets/ab8ef4d8-fc94-4bb4-bf51-87b4acc2ddc0" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230649" src="https://github.com/user-attachments/assets/faa839cb-38c0-4a0d-83ea-50689484ac6a" />

Puse mi maquina en escucha

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230707" src="https://github.com/user-attachments/assets/d9f08e03-4e0e-4db4-a3f8-aede9e6a1730" />

y obtuve acceso a la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230720" src="https://github.com/user-attachments/assets/70e61b5d-681e-497d-81b2-c0c113afa6b6" />

Bsuque algunos archivos a ver si encontraba la flag, pero en vista que no procedi a listar los binarios a ver cual me funcionaba, dentro de los cuales encontre uno que me llamo mucho la atención

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 230809" src="https://github.com/user-attachments/assets/403a7b2b-aa3f-4deb-bd85-1544d4f54857" />

# Explotación

Busque en gftobinds a ver si habia manera de escalar privilegios y encontre uno asi que lo probe y obtuve acceso como root

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 231119" src="https://github.com/user-attachments/assets/844e55e0-f3da-4fd6-b9e0-1925ba757189" />

Busque los archivos y encontre la flag.txt

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 231246" src="https://github.com/user-attachments/assets/19ffd0e4-2c4c-433f-a1bf-b6774ec26708" />

Maquina *POWNED*
