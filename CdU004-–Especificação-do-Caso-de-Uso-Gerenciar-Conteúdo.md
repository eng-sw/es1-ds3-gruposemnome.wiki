# CdU003 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="https://github.com/eng-sw/es1-ds3-gruposemnome/blob/master/fotoGitt.jpg"/>

**Resumo**: O administrador gerencia todos os materiais enviados para o site podendo escolher os que ser o mesmo será postado ou não, caso não seja emite um email avisado a não postagem.  
**Tipo**: Concreto   
**Atores**:  
 - Primário: Definir o ator primário  
 - Secundário: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:

P1. O administrador se autentica no sistema. ([IV002](https://eng-sw.github.io/es1-ds3-gruposemnome/loginADM.html)) ([E1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU003-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerar-Alerta#e1-o-sistema-n%C3%A3o-consegue-conex%C3%A3o-com-a-internet))  

P2. O sistema apresenta a tela de administrador. (IV003(https://eng-sw.github.io/es1-ds3-gruposemnome/CaixaDeAcessoAosDados.html))  

P3. O administrador clica em caixa de conteúdos. ([E2](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU004-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerenciar-Conte%C3%BAdo#e2-caso-n%C3%A3o-tenha-nenhum-conte%C3%BAdo-na-caixa-de-conte%C3%BAdos))  

P4. O sistema apresenta os conteúdos enviados pelos usuários. (IV004(https://eng-sw.github.io/es1-ds3-gruposemnome/LISTADEDADOS.html))  

P5. O administrador seleciona um material. ([A1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU004-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerenciar-Conte%C3%BAdo#a1-o-administrador-seleciona-o-bot%C3%A3o-submeter)) ([A2](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU004-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerenciar-Conte%C3%BAdo#a2-o-administrador-seleciona-o-bot%C3%A3o-excluir))  
 

## Fluxos    

### A1 O administrador seleciona o botão submeter.  

A1.1. Após o administrador selecionar um material, ele clica em submeter. (IV005(https://eng-sw.github.io/es1-ds3-gruposemnome/telaGerenciarConteudo.html))  

A2.2. O sistema exibe uma mensagem de confirmação. ([MSG007](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg007))  

A3.3. O conteúdo é submetido.  

A3.4. O caso de uso se encerra.

### A2 O administrador seleciona o botão excluir

A2.2. Após o administrador selecionar um material, ele clica em excluir.  

A2.2. O sistema exibe uma mensagem de confirmação.  

A3.3. O conteúdo é excluído. (inclui [CdU003 - Especificação do Caso de Uso Gerar Alerta](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU003-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerar-Alerta))

A3.4. O caso de uso se encerra.


## Fluxos de Exceção:  

### E1. Autenticação Inválida de Administrador.
E1.1.  O sistema informa que há um erro de dado invalido.([RNG007](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rgn007),[MSG006](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg006))

E1.2. O administrador deve informar os dados novamente.

E1.3 Caso de uso se encerra.

### E2. Caso não tenha nenhum conteúdo na caixa de conteúdos.

E2.1. O administrador clica em caixa de conteúdos em P3.  

E2.2. O sistema retorna a lista de conteúdos.  

E2.3. O administrador sai da página e retorna a página inicial.  

E2.4. O caso de uso se encerra.