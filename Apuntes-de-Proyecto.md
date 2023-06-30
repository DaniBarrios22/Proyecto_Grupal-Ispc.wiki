Clonar Repositorio:
git clone  https://github.com/DaniBarrios22/Proyecto_Grupal-Ispc.git

       FRONT-END
1) npm install dentro de C:\...\Proyecto_Grupal-Ispc\Front-end\CapacitApp

2) npm install -g json-server (instalación global) (si no se hizo antes)
   json-server --watch db.json   dentro de C:\...\Proyecto_Grupal-Ispc\Front-end\CapacitApp

3) Comando: ng serve -o  dentro de C:\...\Proyecto_Grupal-Ispc\Front-end\CapacitApp

4) Abrir http://localhost:4200/

 

**   Para prueba de pago: 
  Datos de la tarjeta fake que se generó para probar el funcionamiento

     - Card Type: Visa
     - Card Number: 4032035573581451
     - Expiration Date: 09/2028
      - CVV: 952




       BACK-END
1) Crear entorno virtual venv en carpeta de Proyecto, C:\...\Proyecto_Grupal-Ispc

   Comando: python -m venv venv ( o py -m venv venv)

2) Activar entorno virtual, dentro de C:\...\Proyecto_Grupal-Ispc\venv\Scripts> activate


   (o en VSC presionar F1, >Python: Select Interpreter el recomendado con venv. Con esto queda activado en todas las nuevas terminales. Para desactivar 
   en una terminal, volver a ruta C:\...\Proyecto_Grupal-Ispc\venv\Scripts>deactivate)

3) Agregamos requirements.txt, ejecutamos dentro de C:\...\Proyecto_Grupal-Ispc\Back-end\capacit

   Comando: pip install -r requirements.txt

4) python manage.py runserver

5) Levantar servidor/admin :  http://127.0.0.1:8000/admin para acceder a panel de Django

   Usuario: Administrador
   Contraseña: 1234

   Usuario: admin@example.com
   Contraseña  test12345

6) Instalar Extensión SQLite en VSC para ver BD
   O ver  DB Bowser 
