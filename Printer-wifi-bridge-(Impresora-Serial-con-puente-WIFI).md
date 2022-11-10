**Welcome to the printerwithwifibridge wiki**

The goal for this wiki is the document process for personal project with jeeplab wifi bridge for esp8266 cards and a esc pos printer. I used this experience for a parking system created with b4a, java and php scripts.

****Bienvenido a el Wiki de Puente wifi para Impresora ESC/Pos****

La meta de este wiki es documentar el proceso de un proyecto personal con el wifi bridge creado por Jeeplabs para los microcontroladores wifi esp8266 y
la impresora esc pos. Yo use esta experiencia para un sistema creado con basic for android (B4A), Java y scripts de PHP.


***


****Un vistazo General:****

Una foto panorámica del proyecto que tratamos debe incluir una impresora esc pos conectada al módulo esp8266 (en mi caso use un esp8266 Wemos D1 R1 pero puede ser cualquier modulo con el chip esp8266, inclusive el esp01) a través de un módulo TTL-RS232 para el acondicionamiento de voltajes, ya que los esp8266 tienen solo niveles TTL. 

_El esp8266 debe grabarse con el firmware del jeelabs wifi bridge_. Una vez hecho esto, el firmware funciona como un Access point con el nombre ESPXXXXX
al que debemos conectarnos con el celular o una computadora. Al hacerlo, nos proporcionara la dirección ip 192.168.4.1 para configurarlo vía navegador. Entraremos a un grupo de amigables páginas de configuración y monitoreo.  Están explicadas a detalle en la pagina de github de jeelabs.

Una vez configurada la conexion a una red como cliente (STA), el esp8266 se conecta ahora a la red que hayamos configurado y toma ahora una ip de la propia red. Con esta dirección ip podremos entrar de nuevo a las páginas de configuración y, adicionalmente, con la impresora conectada, podremos mandar a imprimir a la dirección ip con el puerto 23, una vez configurado en la pagina del wifibridge el pin de salida de telnet para el esp8266.

En mi caso, configure una impresora wifi en Windows 10 y funcionó. Así mismo hice un programa que enviaba cadenas de comandos esc pos al puerto serial virtual, eligiendo una impresora genérica de Windows 10 y también funcionó. La tercera prueba fue enviar a imprimir desde una app creada en Basic for Android que abría una conexión telnet al puerto 23 con el módulo esp8266 con el firmware de wifibridge cargado previamente.

Una vez abierta la sesión telnet con el módulo desde la app es sumamente estable y transparente la impresión. Pude enviar todo tipo de comandos esc pos y todos los proceso tal cual hubiese conectado la impresora directamente con un cable.

Intenté enviar códigos de barras y, todo lo que pude enviar a través de un cable directo lo pude hacer también por el puente.

 
***



Video explanation the system (Video explicativo del sistema):

[Esplink](https://www.youtube.com/watch?v=mtazgora9xE)

**Youtube video text:**

In this video I'll show you how to setup and configure [#ESPLINK](https://www.youtube.com/hashtag/esplink) on an ESP8266 ESP-01 to act as a transparent serial to Wi-Fi bridge. ESP-LINK is used to send and receive serial data/commands from an Arduino UNO (or potentially any serial device) over a WLAN. Additionally, ESP-LINK enables us to program our micro-controller platform over the air!

I give an overview of how to flash the firmware to your ESP8266 device as well as a brief tour on all the features ESP-LINK offers. How to setup and configure virtual COM ports on a PC using opensource and freeware software such as [#com0com](https://www.youtube.com/hashtag/com0com), [#com2tcp](https://www.youtube.com/hashtag/com2tcp) and HW Virtual Serial Port.

And lastly how to integrate and test all these systems together so you are able to see data fly over the air!

Once you're up and running, you can take this further and develop the system suit your specific needs.

[0:07](https://www.youtube.com/watch?v=mtazgora9xE&t=7s) Introduction
[0:56](https://www.youtube.com/watch?v=mtazgora9xE&t=56s) Potential Applications
[1:21](https://www.youtube.com/watch?v=mtazgora9xE&t=81s) System Diagram
[2:01](https://www.youtube.com/watch?v=mtazgora9xE&t=121s) How to Program and Flash an ESP8266 ESP-01
[2:30](https://www.youtube.com/watch?v=mtazgora9xE&t=150s) Flashing ESP-LINK
[4:46](https://www.youtube.com/watch?v=mtazgora9xE&t=286s) Configuring ESP-LINK
[8:48](https://www.youtube.com/watch?v=mtazgora9xE&t=528s) ESP-LINK Feature Overview
[10:53](https://www.youtube.com/watch?v=mtazgora9xE&t=653s) Upgrading ESP-LINK Firmware OTA
[11:18](https://www.youtube.com/watch?v=mtazgora9xE&t=678s) Using the ESP-LINK Web Server
[11:37](https://www.youtube.com/watch?v=mtazgora9xE&t=697s) Circuit Diagram
[13:30](https://www.youtube.com/watch?v=mtazgora9xE&t=810s) Testing ESP-LINK using a Putty + USB-Serial Programmer
[14:12](https://www.youtube.com/watch?v=mtazgora9xE&t=852s) Arduino UNO Sketch for testing ESP-LINK
[14:54](https://www.youtube.com/watch?v=mtazgora9xE&t=894s) Virtual COM Port System Diagram
[15:20](https://www.youtube.com/watch?v=mtazgora9xE&t=920s) Virtual COM Port Application Options
[15:37](https://www.youtube.com/watch?v=mtazgora9xE&t=937s) Setting up and configuring com0com + com2tcp
[18:16](https://www.youtube.com/watch?v=mtazgora9xE&t=1096s) Testing ESP-LINK using Putty + com0com + com2tcp
[18:55](https://www.youtube.com/watch?v=mtazgora9xE&t=1135s) Setting up and configuring HW VSP3 - Virtual Serial Port
[20:25](https://www.youtube.com/watch?v=mtazgora9xE&t=1225s) Testing ESP-LINK using Putty + HW VSP3 + Arduino IDE Serial Monitor
[21:55](https://www.youtube.com/watch?v=mtazgora9xE&t=1315s) Uploading a Sketch to the Arduino UNO over Wi-Fi
[23:16](https://www.youtube.com/watch?v=mtazgora9xE&t=1396s) Fin

com2tcp command: com2tcp --baud 115200 --ignore-dsr \\.\CNCB0 10.1.1.194 23

GitHub: [https://github.com/SINConsulting/LabV...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa0NYWWNDR2hXOVBvSlFzaXo5WWZrOXVtVzVxQXxBQ3Jtc0tsMVdtU1VybjdJWnh4bkJELW43WUpRRUUweTUtTDJ5djlhM2J3Z1BIWG53MzdaOW1MbGNYWWh6ekdWZmpQOWJ3eHR6OWhYUkVnTXVDU1Z6ekpFc095bjlhYVVraWpmZEdlZ1hSb0h2Qm9EZzVLb3VpVQ&q=https%3A%2F%2Fgithub.com%2FSINConsulting%2FLabVIEW-Basics&v=mtazgora9xE)
LBRY - [https://open.lbry.com/@SINConsulting](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbjV2RlE3bU5OcnJPLWtfemgxYkEyNk43anZKQXxBQ3Jtc0ttcndSRlhZWklEQU1CT1hET2JvOG5JM3BvQ1RIa2IycU9rY0Iyb3djckR3dDlLUXdhMnJrVWpibGlNdVc2TVpCLXBrckJFcm9NeU1YN0xUa25QZ0lITDNzaTVaeC1EMnUtOEZNNUFnRF9SUzRFb05OOA&q=https%3A%2F%2Fopen.lbry.com%2F%40SINConsulting&v=mtazgora9xE)
LinkedIN - [https://www.linkedin.com/company/sinc...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFA1OWxJNWxSX3JOOTdLVXhpaExrX3Y1STQxUXxBQ3Jtc0tuUHlPVUJQd2xVRXEtdVpTc0pXdjF1a08tSXBrdzlSblJrejZuQndVcnVTb3Qwem94UEdkMzNaNXI3dVFTNVZnbU9sU2xxSGFEQ29DTmZsVndaMzFfSHNDaE96Vm1LSExwZnMzcU5kbXF1cmtlUkZyTQ&q=https%3A%2F%2Fwww.linkedin.com%2Fcompany%2Fsinconsulting&v=mtazgora9xE)
Fiverr - [https://www.fiverr.com/share/WoPraX](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFVzck1keVVGdnlIWTV4a2NfSlliTkFCTWRmUXxBQ3Jtc0tseUJGNHlFbF8yLTNXV3dGUTBSdmEydHY5TGExeVVrTWRIbnViMWZrX1NJRng1MmF4dF9vNTNxTjlRZk1ranZIdXJ4dXdXdW9aQUtRZmhsRUg1WFRYVlZFN2VValpoc3FnMElONHBVVE9LOEpLZEtnVQ&q=https%3A%2F%2Fwww.fiverr.com%2Fshare%2FWoPraX&v=mtazgora9xE)

Contribute and ask questions here:
[https://forums.ni.com/t5/LabVIEW/LabV...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqay1nSTN2WHV3Vm04RWdUV1lHOC02eFlIX2dBUXxBQ3Jtc0ttMzhINTdvSnp0YlF0Nmo5c01zYklkVnVQbWExM0hMUlZBZzdUeXlZaUYxVHYzRHVYQjdXRTJOekRRaTAwVVM2OHpKbS1saGxLS3ZTNVd6VTYyUUMyWkxVd2lCUC11T2g3WGFaVEttZDlGZnY2NXVoTQ&q=https%3A%2F%2Fforums.ni.com%2Ft5%2FLabVIEW%2FLabVIEW-Tutorials-Programming-an-Arduino-using-LINX%2Fm-p%2F3956614&v=mtazgora9xE)

References:
ESP-LINK: [https://github.com/jeelabs/esp-link](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa3J4eWNWTTJIT3RqVl84dXE4cFdoTEZrWXV0UXxBQ3Jtc0trMDBDUGx3VDFVRGJVYjJIcGtpRHhhTHlSS1djVFIwWWhDRzFOQU5hZy1MekRuNzBHckpObnZMRUo2cWJuV1VDMDd1YnNqQS14U3ZxUUpLMUEySXNQNGpiQWEza2ZtRjlOYWxyQUh3ZmlsejVKaWZOaw&q=https%3A%2F%2Fgithub.com%2Fjeelabs%2Fesp-link&v=mtazgora9xE)

Flashing an ESP-01: [https://youtu.be/s-s0ttA4c_4](https://www.youtube.com/watch?v=s-s0ttA4c_4&t=0s)

Boot Mode Selection: [https://github.com/espressif/esptool/...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbW52OEY0Nk10STEtUG5CcUtTRmJNd2d0b2hiUXxBQ3Jtc0tsamRLOGZOSWZ5ZDNQY0hXc2V5YlJ5YkRmX3R1R01CNVMzV0NFUVZhejhBejhKT1pHVWJmZ3JIVXZEZEhpVmdDNDNWdG1PNW8wN3FGT00tbXppa1Q4b1FmYmphcV8tM3JuZjdCdnRYODU2YmFQamQtYw&q=https%3A%2F%2Fgithub.com%2Fespressif%2Fesptool%2Fwiki%2FESP32-Boot-Mode-Selection&v=mtazgora9xE)

Flashing tool: [https://www.espressif.com/en/support/...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbEd6aWRXNU5nMlVGV184YzROcXo0eDh6X3VhUXxBQ3Jtc0trQmUwekZsd0NCTEkzeGtGbkNuQVh2eVFpV0NSLVc5bmV2VUM0NWZzYjQ3LWFSblllUnpuTm5QanNxVkN6aDFJVUdfcHl5WHJhU1JlQ1RSUlcxemxkT3ZsMXRtOEUtTjV6VGtKLVZBRzl3RjZwakhZdw&q=https%3A%2F%2Fwww.espressif.com%2Fen%2Fsupport%2Fdownload%2Fother-tools&v=mtazgora9xE)

MQTT: [https://1sheeld.com/mqtt-protocol/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbThUTXlLV2FDT3Y0dWdtQjNrSy1NTWhNZDlhZ3xBQ3Jtc0tuVmZMcHJSWFdnVFhhWmhOdkk1dmg1eTl4VHBrMkhNX2YweTY4R08xSEE1Ym5tSV9zejlmS3ViNkFPU1BZSVd4ZUNPWXJ5b3AzcWIwZjF0OWg4djdwdE9qcVFYcl9zcUFKeTc4Wkw2N2lZck8tXzgtaw&q=https%3A%2F%2F1sheeld.com%2Fmqtt-protocol%2F&v=mtazgora9xE)

REST: [https://medium.com/@sagar.mane006/und...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa2RIc1dvM04yZXpLbFUwVmVMWUhjYm4tcE1LUXxBQ3Jtc0tuTDNlUDlLY1ZJWFJVYV9SZ0oxblJQbjlNYjNEVmhJZ2ZVYV9wTG4xSXN4QWZtc0hLY292SlBtTVZSZzVOdmlYYU04dGE2emJ5a0trdDltRVJLd1VjRXJ3a0h0SVo0aEpNNDR1VTdBZVRDMVFfRmFXaw&q=https%3A%2F%2Fmedium.com%2F%40sagar.mane006%2Funderstanding-rest-representational-state-transfer-85256b9424aa&v=mtazgora9xE)

Putty: [https://www.putty.org/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbV95RHRVSnVBZTMwVlE1Q0w3ZENZSS1NdVFad3xBQ3Jtc0ttdUo4Y19PS1JyekpPb05IQ1pwb0JuTlJnVHpGVUw0SXpHbWthTjN4dG0yaWlFcnNvUDZRaVNnUTQzeHltOWtTYlVwYjE5bHBHZGRUbUdmeDZINWVkMzh2ZGlUYVg0UDVTUFVZcXRQSEFpNkg1bDRkVQ&q=https%3A%2F%2Fwww.putty.org%2F&v=mtazgora9xE)

com0com: [https://sourceforge.net/projects/com0...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbjZoT1JWV3ZRQ3NkS1BUWGtpOWNtWHVLemFSZ3xBQ3Jtc0ttY1E0bG16VWlvaldhNDluT1hPREJPQTctcGhNcXdzdC1oOHZKNGRmVUM2Y3MxUnRYNlpEaTlhQjZFZks0alViNjlHM09Tcmdrdkh5MlJJMlR3TTU4LTJYQ056REVfcVlMTFpKQzN4U1Jub0pma1FIaw&q=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fcom0com%2F&v=mtazgora9xE)

HW VSP3: [https://www.hw-group.com/software/hw-...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbUczOVR1SEFYYl83ejJpcEVyOHlsUVlGWDFlQXxBQ3Jtc0ttNV9KRWRjbG45R1pCaFZvNkFyUzhmTlBkb2lxMlc0XzNXWkd6MXJ3Vm5VMUFLc09vS2FDLUt6dWJSUDEwX1VxMUZ5cGV5V0lTWjZ0RFAyUnN2Q2xOR29lVE9Ld2JreHBFcWJXaGJjaTV5SjNaR2Z2NA&q=https%3A%2F%2Fwww.hw-group.com%2Fsoftware%2Fhw-vsp3-virtual-serial-port&v=mtazgora9xE)

(The last part no have traslation, sorry)  (La seccion anterior la copie y pegue directamente de la descripcion del video y no tiene traduccion)



**Adding a Printer:**

The esc/pos printer is epson. The model is TM88II and just now is discontinued but for my aplication is perfect because i need to print barcodes with the
folio number and some text, only.

At fact, with this project is possible to use any esc pos printer. The requeriment is only the serial port, TTL or RS232, adding Level shift module.
The interface between the esp8266 and the printer is only the shift level module. This came with db9 connector and, for the other side, only need two 
cables por the energy (5 volts and gnd) and one cable for the data TTL. The recepcion from the printer is opcional, because I use Null cable configuration. This for no need to manage the DSR/DTR handshaking protocol.


***


**Agregando una Impresora**

La impresora esc/pos es epson. El modelo es TM88II y ahora mismo está descontinuada pero para mi aplicación es perfecta porque solo necesito imprimir códigos de barras con el número de folio y algo de texto. Este modelo de impresora ya no es tan nuevo y sin embargo imprime facilmente codigos de barras
en estandar EAN13. EAN13 es facil de generar desde un microcontrolador o una app.

De hecho, con este proyecto es posible utilizar cualquier impresora esc pos. El requerimiento es solo que el puerto sea serial, ya sea  TTL o RS232. Si es RS232, agregando el módulo de cambio de niveles se puede conectar. La interfaz entre el esp8266 y la impresora es solo dicho modulo que ya  viene con conector db9 y, por el otro lado, solo necesita dos cables para la energía (5 voltios y tierra) y un cable para los datos TTL. La recepción desde la impresora es opcional. Yo utilizo la configuración de cable nulo. Esto para no tener la necesidad de administrar el protocolo de protocolo de enlace DSR/DTR.



![image](https://user-images.githubusercontent.com/36972746/200973885-6ae430e4-1d3e-47eb-87d8-6b768158fc3f.png)

![image](https://user-images.githubusercontent.com/36972746/200974035-3c5443fe-5437-4974-bb73-243551498913.png)


![image](https://user-images.githubusercontent.com/36972746/200974426-3bce7ce0-5878-4e66-a9bb-2ff270e29716.png)

![image](https://user-images.githubusercontent.com/36972746/200974590-c8fb1d2a-6206-47b4-8efc-9c6802099c29.png)


**All about the printer connect experience at this page (Todo acerca de la experiencia de conectar la impresora en esta pagina):**

https://forum.arduino.cc/t/impresora-termica-epson/664167


When the electronic part is cover we pass to the Esp8266.

**ESP8266 like wifibridge:**

There are to many references about the wifi bridge. Some links:

https://github.com/jeelabs/esp-link

The programming procedure for the esp8266 is very easy using this page:

(El procedimiento para programar el esp8266 con el firmware wifibridge es sencillo usando la informacion en esta pagina):




