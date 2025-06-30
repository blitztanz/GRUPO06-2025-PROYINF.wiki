## APIs implementadas: 

* Se está trabajando en el login con la API de Google, que ya está implementada!

La API se usa cuando un usuario hace click para ingresar a la página. El sistema verifica su correo a través de OAuth2.

## Se llama a /login/google:

Se usa GET para redirigir al usuario a que se autentique su cuenta. Se genera una URL de autorización que tiene client_id, redirect_uri y code. Se redirige a accounts.google.com para que el usuario inicie sesión.

## Se usa /auth/callback:

Se usa GET para obtener el código de autorización que da la API cuando el login es exitoso. En el proceso interno, se hace POST al dominio https:://oauth2.googleapis.com/token. Si es exitoso, se redirige al frontend y se inicia sesión.

