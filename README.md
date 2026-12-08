<H1> tela de cadrastro </H1>

<img width="1890" height="840" alt="image" src="https://github.com/user-attachments/assets/09f587af-4ae9-4455-91bf-aff64075101b" />
<h1>tela de login </h1>

<img width="1597" height="801" alt="image" src="https://github.com/user-attachments/assets/cf050228-ca2c-42b1-97fd-8a4acfae1689" />

<h2> codigos </h2>

<br>
<h1>HTML</h1>

````
<!DOCTYPE html>
<html lang="pt-br">
<head>

<div>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tela de login</title>
    <link rel="stylesheet" href="css/telalogin.css">
 </head>
 <body>
    <h1>seja bem-vindo!</h1>
    <p>faça login na sua conta </p>
    <input type="text" placeholder="digite seu usuario">
    <br>
    <input type="password" placeholder="digite sua senha">
    <br>
    <button onclick="login()">login</button>
 
</div>
  
</body>
</html>
````

<br>

<h1>JavaScript</h1>

 
````
javascript
function login() {
       
      let nome = document.getElementById("nome").value;
      let senha = document.getElementById("senha").value;
  
  };
  
  function button() {
      alet("funcionando");
  }
  ````


<br>

<h1> CSS </h1>

````
body{
    background-color: #ffffff;
    font-family: Arial;
    display: flex;
    justify-content: center;
    align-items: center;    
    height: 100vh;
}

input{
    padding: 10px;
    margin: 5px;
    border-radius: 8px;
}

button{
    padding: 10px;
    margin: 5px;
    border-radius: 8px;
    background-color: #24476c;
    color: white;
    border: none;
    cursor: pointer;
}

div{
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #64b6cd;
    padding: 20px;
    border-radius: 10px;
    gap: 10px;
}

````


