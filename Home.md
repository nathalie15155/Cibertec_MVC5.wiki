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


Commit Stage:
Pull git pull
msbuild
NUnit - Selenium -Phantamps
Nugget

Automate Stage:
-Install
--Smoke test (Validar ambiente)
-Integration test (Validar que todos los módulos no estén caídos)
-Funtional Test ((regresión)Prueba Funcional de todo lo que se ha hecho en un periodo largo, esto no se ejecuta siempre  ya que es muy largo, se podría ejecutar en la noche)
-Acceptance test (Se prueba siempre lo que se esta cambiando)
-Load Test
-Confirmation Package

Acceptance Stage
-Install
-Smoke Test
-Manual Test (Testeo manual de aplicación)
- Usability Test
-Confirm package

Release Stage(Automatización para despliegue)
-Install
-Smoke Test
-Blue/Green
-Canary Release
-A/B Testing
-Monitoring