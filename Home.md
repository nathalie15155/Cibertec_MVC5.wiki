Para intranet y extranet Modificar web.config:  <authentication mode="Windows" />
Para intranet
Imagen01

Para Extranet
Imagen02
Subsistema de confianza(Trazabilidad)
Imagen03
Imagen04
Imagen05
Imagen06
Internet
Colocar en el WebConfig
<authentication mode="Forms">
      <forms loginUrl="~/Seguridad/Login" name="ntwsec"></forms>
    </authentication>

Imagen07
Imagen08

Buscar Implementar rol manager mvc
Web Service Security Patterns
Patterns & practices improving web services security
XSS
<%:HTMEncode
URLEncode
ValidateAntiForgeryToken
