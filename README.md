<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário de Cadastro</title>
</head>
<body>
 
</header>
<main>
     <h2>Cadastre-se</h2>
     <form action="index.html" method="get">
        <fieldset>
           <legend>Dados Pessoais</legend>
           <label for="nome">Nome:</label>
           <input required type="text" id="nome" name="nome">
           <br><br>
           <label for="email">E-mail:</label>
           <input required type="email" name="email">
    
           <label for="senha">Senha:</label>
           <input required type="password" id="senha" name="senha">
           
           <p>Selecione o Gênero</p>
           <input type="radio" id="masc" name="genero" value="masculino">
           <label for="masc">Masculino</label>
           <input type="radio" id="fem" name="genero" value="feminino">
           <label for="fem">Feminino</label>
        
        
        </fieldset>
        <p>
    
        <fieldset>
            <legend>Data de Nascimento</legend>
            <input type="date"> 

        <select id="estado" name="estado">
            <option value="">Selecione seu Estado</option>
            <option value="BA">Bahia</option>
            <option value="RJ">Rio de Janeiro</option>
            <option value="SP">São Paulo</option>
            <option value="MG">Minas Gerais</option>
        </select>

        </fieldset>
        
        <br>
        
        <fieldset>
    
            <legend>Observações</legend>
            <textarea id="msg"></textarea>

        </fieldset>

        <br>

        <button type="submit">Cadastrar</button>

        </form>
</main>

<footer>
    <p>Desenvolvido por Felipe Rangel</p>
    <a href="https://github.com/felrang" target="_blank">Meu GitHub</a>
</footer>

</body>
</html>
