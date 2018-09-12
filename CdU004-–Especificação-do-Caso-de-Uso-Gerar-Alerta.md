# CdU004 - Especificação do Caso de Uso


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
P1. Em {O sistema requisita envio de conteúdo}
P2. O sistema gera alertas por email para todos os envolvidos. (E1)
P3. O caso de uso volta para o caso de uso base em {O sistema requisita envio de conteúdo}.

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 O usuário clica no botão cancelar.  

A1.1. O usuário clica no botão cancelar do formulário. (IV005)  

A1.2. O sistema exibe uma mensagem de confirmação. ([MSG006](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg003))  

A1.3. O caso de uso se encerra.  

## Fluxos de Exceção:  

### E1. O sistema não consegue conexão com a internet  

E1.1 O sistema não consegue enviar os emails para os envolvidos.  
E1.2 O sistema envia uma mensagem de erro ao usuário. ([MSG005](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg005))  
E1.3 O caso de uso se encerra.  
