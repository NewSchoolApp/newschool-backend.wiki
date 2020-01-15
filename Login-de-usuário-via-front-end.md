Todas as rotas do sistema estão asseguradas com uma autenticação baseada em roles. Essas roles são atribuidas a usuários retornados no momento da autenticação.

Os fluxos de autenticação são chamados de **grant type**

Para fazermos login com algum usuário no front end, usamos o grant type **password**.

Para nos autenticarmos com um usuário, precisamos seguir um fluxo:

### Criando o header Authorization
  Precisamos de um header **Authorization** na chamada. O Authorization é criado a partir do name e secret de credenciais que são criadas no banco de dados. Essas credenciais são a forma de dizer ao sistema que conhecemos sua aplicação e você pode usa-la.

  Primeiro, pegamos o name e o secret e o juntamos em uma string, separando-os apenas por `:` (dois pontos), exemplo: "clientname:clientsecret".
```javascript
const clientName = 'clientName';
const clientSecret = 'clientSecret';
const joinUpClient = `${clientName}:${clientSecret}`;
```

- Tendo juntado em uma string, transforme essa string em base64, exemplo: btoa("clientname:clientsecret"),
```javascript
const base64Client = btoa(joinUpClient);
```


- Com a string já transformada em base64, agora só precisamos adicionar o prefixo "Basic" ao nosso client credentials
```javascript
const basicAuthorization = `Basic ${base64Client}`;
```

### Montando a requisição

Para usamos o Grant Type password, além de mandarmos o header *Authorization*, precisamos também mandar 3 campos no corpo da requisição:
- grant_type: Identificador do fluxo
- username: E-mail do usuário
- password: Senha do usuário

Como seguimos o padrão Oauth2, o corpo que mandamos precisa ser do tipo "form-data"
```javascript
cons bodyFormData = new FormData();
bodyFormData.set('grant_type', 'password');
bodyFormData.set('username', 'my@user.com');
bodyFormData.set('password', 'userpassword');

axios({
    method: 'post',
    url: '<backend_url>/oauth/token',
    data: bodyFormData,
    headers: {'Content-Type': 'multipart/form-data' }
    })
    .then(function (resposta) {
        //Caso de sucesso, onde o retorno sera um objeto possuindo o accessToken responsável por fazer as requisições a api
        console.log(resposta);
    })
    .catch(function (resposta) {
        //Caso de erro, onde a resposta pode ser tanto uma resposta da api quanto algum erro genérico
        console.log(resposta);
    });
```

A resposta sendo 200, guarde a resposta no localstorage ou onde melhor desejar, pois o accessToken que é retornado deve ser enviado em cada requisição, pois só assim podemos validar as permissões do usuário.