# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001. Plataforma disponível em português.
* RNF002. Todas as páginas do site devem seguir o layout do [Dorne](https://colorlib.com/wp/template/dorne/) do Framework Bootstrap.
* RNF003. Durante o preenchimento de algum campo de texto, as setas do teclado devem facilitar o processo caso seja necessário percorrer alguma palavra do campo.

## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  
* RNF004. Em caso de perda de conexão, o servidor principal de reiniciar em até 5min.
* RNF005. O sistema deve suportar até 1000 usuários. 
* RNF006. Os dados relacionados à análise enviados pelo usuário serão criptografados dando acesso única e exclusivamente ao administrador.
## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF007. Tempo de resposta para a postagem de comentário deve ser de até 30seg com internet estável.
* RNF008. A pesquisa por categoria não pode ultrapassar 30 segundos no retorno das informações.
* RNF009. O sistema de login deve verificar os dados no banco de dados em até 10 segundos.

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF010. Sistema deve funcionar adequadamente em todas em versões do Chrome.
* RNF011. Uma manutenção semestral será feita com o objetivo de corrigir bugs, possíveis erros de implementação, além de atualizar o sistema com o objetivo de trazer maior conforto para os usuários.
* RNF012. O sistema de envio de imagens deve suportar arquivos de até 20MB.
