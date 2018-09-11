# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Usuário]-(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante),(Enviar Conteúdo Categoria Restaurante)^(<<abstract>> Enviar Conteúdo)"/>

*Resumo*: resumo do caso de uso.  
*Tipo*: Concreto / Abstrato  
*Atores*:  
 - Primário: Definir o ator primário  
 - Secundário: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. Em {O usuário seleciona uma categoria}  
  
P2. O sistema apresenta o formulário de envio de parecer de restaurante. (IV001) ([RNG002](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng002))  

P3. O usuário preenche as informações.  
    
P4. O usuário requisita o envio. (E1)  

P5. O sistema exibe mensagem de confirmação. ([MSG001](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg001))  

P6. O caso de uso se encerra.


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Título do Fluxo  
A1.1. Passo do fluxo alternativo.  
A1.2. Passo do fluxo alternativo.  
A1.3. Passo do fluxo alternativo.  

<a name="a2"/>

### A2. Título do fluxo.
A2.1. Passo do fluxo alternativo.  
A2.2. Passo do fluxo alternativo.  
A2.3. Passo do fluxo alternativo.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. O Usuário informa dados inválidos.  

E1.1. Em P4 o usuário requisita o envio dos dados.  

E1.2. O sistema verifica os dados preenchidos e imprime uma mensagem. ([RNG005](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng005))([MSG002](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg002))  

E1.3. O sistema requisita os dados novamente.  

E1.4. O caso de uso se encerra.  
