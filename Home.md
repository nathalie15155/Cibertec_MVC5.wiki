Para intranet y extranet Modificar web.config:  <authentication mode="Windows" />
Para intranet


Para Extranet

Subsistema de confianza(Trazabilidad)



Internet
Colocar en el WebConfig
<authentication mode="Forms">
      <forms loginUrl="~/Seguridad/Login" name="ntwsec"></forms>
    </authentication>



Buscar Implementar rol manager mvc
Web Service Security Patterns
Patterns & practices improving web services security
XSS
<%:HTMEncode
URLEncode
ValidateAntiForgeryToken
