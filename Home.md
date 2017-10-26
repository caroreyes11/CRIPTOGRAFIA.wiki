
<!-- SCRIPT CONTROL DE COOKIES -->
<script type="text/javascript">
//<![CDATA[
function controlcookies() {
         // si variable no existe se crea (al clicar en Aceptar)
    localStorage.controlcookie = (localStorage.controlcookie || 0);
 
    localStorage.controlcookie++; // incrementamos cuenta de la cookie
    cookie1.style.display='none'; // Esconde la política de cookies
}
//]]>
</script><!--- Codigo para la política de cookies-->
<!--- Codigo para la política de cookies-->
<!--Código HTML de la política de cookies -->
<!--La URL incluida es la parte que se ha de modificar -->
<div class="cookiesms" id="cookie1">This website uses cookies, you can see our <a href="https://www.tour.com/aviso-legal-1/">the cookie policy, here</a> If you continue browsing you are
accepting it <button onclick="controlcookies()">Accept</button>
<div class="cookies2" onmouseover="document.getElementById('cookie1').style.bottom =">cookie policy</div>
</div>
<script type="text/javascript">
//<![CDATA[
if (localStorage.controlcookie>0){ 
document.getElementById('cookie1').style.bottom = '-50px';
}
//]]>
</script><!-- Fin del código de cookies =-->
