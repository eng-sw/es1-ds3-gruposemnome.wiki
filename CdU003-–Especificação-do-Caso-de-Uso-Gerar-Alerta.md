# CdU004 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Usuário]-(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante),(Enviar Conteúdo Categoria Restaurante)^(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante)>(Gerar Alerta de Email)"/>

*Resumo*:Especificação de caso de uso utilizado para enviar um alerta ao administrador cada vez que é enviado um novo arquivo para avaliação. 

*Tipo*: Concreto / Abstrato  
*Atores*:  
 - Primário: Definir o ator primário  
 - Secundário: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:

P1. Em {O sistema requisita envio de conteúdo}  

P2. O sistema gera alertas por email para todos os envolvidos. ([E1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU003-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerar-Alerta#e1-o-sistema-n%C3%A3o-consegue-conex%C3%A3o-com-a-internet))  

P3. O caso de uso volta para o caso de uso base em {O sistema requisita envio de conteúdo}.  

## Fluxos de Exceção:  

### E1. O sistema não consegue conexão com a internet  

E1.1 O sistema não consegue enviar os emails para os envolvidos.  

E1.2 O sistema envia uma mensagem de erro ao usuário. ([MSG005](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg005))  

E1.3 O caso de uso se encerra.  
