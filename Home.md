
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=es-MX style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Módulo de creación
de cuenta </p>

<div style='direction:ltr'>


Requerimientos   funcionales | Requerimientos no   funcionales
-- | --
RQF1:Los usuario   deben de llenar los siguientes campos para crear una cuenta:       *Nombre(s)   *Apellido(s)   *Teléfono   *Correo   electrónico   *Contraseña | RQNF1: El módulo   de Creación de cuenta debe de verificar que ningún campo se mande vacío.       RQFN2: El módulo   de Creación verifica que todos los campos para crear una cuenta estén en los   siguientes rangos:       -Nombre:   2 a 60   -Apellido:   2 a 60   -Teléfono:   2 a 20   -Correo   electrónico: 2 a 60   -Contraseña:   2 a 30           RQNF3: El módulo   de Creación debe de encriptar la contraseña con SHA1.       RQNF4: El módulo   de Creación no permite tener más de una cuenta con un determinado correo   electrónico.
RQF2: El sistema   debe de notificar al usuario cuando no se cumplen las restricciones para la   creación de una cuenta. |  



</div>

<!--EndFragment-->
</body>

</html>




<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=es-MX style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Módulo Inicio de
sesión</p>

<div style='direction:ltr'>


RQF3: Los usuarios   tienen que llenar los siguientes campos para iniciar sesión en el sistema:       *Correo   electrónico   *Contraseña | RQNF5: El módulo   de Inicio de Sesión debe de verificar que ningún campo se mande como nulo.       RQNF6: El módulo   de Inicio de Sesión debe de verificar todos los campos bajo los siguientes   rangos:       -Correo   electrónico: 2 a 60   -Contraseña:   2 a 30
-- | --
RQF4: El sistema   tiene que notificar al usuario cuando ingresa credenciales inválidas que no   cumplen con las restricciones. |  



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<!--EndFragment-->
</body>

</html>




<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=es-MX style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Módulo de Ventas</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<div style='direction:ltr'>


RQF3: Los usuarios   Clientes deben de llenar los siguientes campos para agregar un elemento al carrito:           La cantidad de elotes a        solicitar    El tipo de elote a        solicitar (Existen: cocido, asado, hervido, esquite).    Toppings para los elotes        (Existen: queso, crema, limón, sal, mantequilla y mayonesa). | RQNF7: El módulo   de Ventas debe de verificar que ningún campo sea nulo o se deje sin   seleccionar.       RQNF8: El módulo   de Ventas tiene que comprobar que, para los campos de Tipo de elote y   Toppings solo pueda ser seleccionado uno al mismo tiempo.       RQNF9: El módulo   de Ventas debe de validar que la cantidad de elotes esté entre: 1 a 30       RQNF10: El módulo   de Ventas valida que el número máximo de elementos en el carrito sea de 20.
-- | --
RQF4: Los    usuarios Clientes deben de  llenar el    siguiente formulario para solicitar todos los elementos que fueron agregados    al carrito:                   Dirección de donde se debe         de entregar (Se especifica la ciudad de entrega, calle, num. Ext y num.         Int).     Los datos de la tarjeta de         crédito,débito (Número de la tarjeta, nombre del propietario, CVV y         fecha de caducidad) | RQNF11: El módulo   de Ventas debe de comprobar que la dirección ingresada cumpla las siguientes   condiciones:           Ciudad de entrega: 3 a 60        caracteres alfabéticos.    Calle: 3 a 80 caracteres        alfabéticos    Num. Ext: un número máximo        de cuatro digitos.    Num Int: un número máximo        de cuatro digitos.
  |  



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<!--EndFragment-->
</body>

</html>

