# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001  
Categorias disponíveis: Restaurantes, Pontos Turísticos e Filmes.
### RNG002  
Formulário categoria Restaurante contento: nome, idade, e-mail, localização, serviços,resenha,imagem;
### RNG003  
Formulário categoria Ponto Turístico contento:  nome, idade, e-mail, localização, ponto histórico, resenha, imagem;
### RNG004 
Formulário  categoria Filme contendo: nome, idade, e-mail,diretor,categoria,resenha,imagem;
### RNG005
Dados informados incorretamente, como por exemplo: dados não preenchidos, email não cadastrado, formato de imagem não aceito pelo sistema.
### RNG006
O usuário pode apenas fazer um envio de parecer diário.
### RGN007
O administrador pode não ser cadastrado e login e/ou senha podem estar incorretos.

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
Titulo: Conteúdo enviado para avaliação.
Conteúdo: Seu conteúdo foi enviado para avaliação com sucesso.

### MSG002:  
Título: Conteúdo com dados inválidos.
Conteúdo: Suas informações contem dados inválidos, verifique e envie novamente.

### MSG003:
Título: Confirmação de cancelamento.
Conteúdo: A requisição foi cancelada, dados perdidos!

### MSG004:
Título: Erro ao enviar parecer.
Conteúdo: Erro! Você já enviou um parecer hoje.

### MSG005:
Título: Erro ao enviar email aos envolvidos.
Conteúdo: Sem conexão com a internet, por favor, tente novamente! Os emails não foram enviados.

### MSG006:
Título: Erro de autenticação do usuário.
Conteúdo: Não foi possível realizar seu login como administrador. Verifique seus dados.

### MSG007:
Título: Conteúdo submetido.
Conteúdo: Seu conteúdo submetido com sucesso.