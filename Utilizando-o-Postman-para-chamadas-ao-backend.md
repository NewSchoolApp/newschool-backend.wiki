Fala galera!

Vim aqui para tirar algumas dúvidas de quem está começando os trabalhos tanto no frontend como no backend. Um dúvida muito comum é, como que eu faço para consumir os endpoint do New School App? Para consumir os endpoint, você precisa passar as credentials e depois o seu token para cada uma das requisições. Vamos aos detalhes.

1. Devemos chamar o endpoint /oauth/token passando o seguinte como Autorization OAuth 2.0 o Access Token TkVXU0NIT09MQEVYVEVSTkFMOk5FV1NDSE9PTEBFWFRFUk5BTFNFQ1JFVA e no corpo da requisição o seguinte JSON

`{
    "grant_type": "client_credentials"
}`

![oauth authorization access token](https://i.imgur.com/9wz4pqG.png)
![oauth request body with credentials](https://i.imgur.com/0JiUkAG.png)

2. A requisição para o endpoint /oauth/token irá retornar o seu accessToken.

![oauth response body](https://i.imgur.com/jpmSSnv.png)

3. Esse accessToken deve ser enviado para a requisição de login api/v1/user como um Authorization Bearer token e no body da requisição deve ser enviado os dados do usuário com sua ROLE.

`{
    "name": "My User",
    "email": "myuser@email.com",
    "password": "123456",
    "confirmPassword": "123456",
    "urlFacebook": "myFacebook",
    "urlInstagram": "myInstagram",
    "role": "STUDENT"
}`

![Bearer token](https://i.imgur.com/lED7ekB.png)
![user object](https://i.imgur.com/BN327AC.png)

4. A requisição acima irá devolver o objeto do seu usuário, caso tenha algum erro com o seu token o mesmo devolverá um erro.


`{
    "id": "512f14fc-1a58-4150-963a-16a8aa548cb6",
    "name": "My User",
    "email": "myuser@email.com",
    "urlFacebook": "myFacebook",
    "urlInstagram": "myInstagram",
    "role": {}
}`

ou

`{
    "statusCode": 401,
    "error": "Unauthorized",
    "message": "jwt expired"
}`

5. Para facilitar o uso, estou compartilhar a collection do postman, onde o token é armazenado em uma variável global e já enviado nos demais endpoint. Se precisar criar um novo endpoint, é somente seguir o modelo do api/v1/user.

`var data = JSON.parse(responseBody);`

`postman.clearGlobalVariable("_token");`

`postman.setGlobalVariable("_token", data.accessToken);`

![store token in global variable](https://i.imgur.com/aPp5B1Y.png)
![use global variable as bearer token](https://i.imgur.com/llyXcwN.png)

6. Dentro do seu postman, clique em importar e selecione importar pelo link (https://www.getpostman.com/collections/ad3843967673522feddc). Isso irá criar uma nova coleção chamada New School.

Swagger do projeto: https://newschoolbrapi-dev.herokuapp.com/swagger/
