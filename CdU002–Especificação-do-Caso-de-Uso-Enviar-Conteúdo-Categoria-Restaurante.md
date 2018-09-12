# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Usuário]-(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante),(Enviar Conteúdo Categoria Restaurante)^(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante)>(Gerar Alerta de Email)"/>

*Resumo*: resumo do caso de uso.  
*Tipo*: Concreto / Abstrato  
*Atores*:  
 - Primário: Definir o ator primário  
 - Secundário: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. Em {O usuário seleciona uma categoria}  
  
P2. O sistema apresenta o formulário de envio de parecer de restaurante. ([IV001](https://eng-sw.github.io/es1-ds3-gruposemnome/enviarMaterialRestaurante.html)) ([RNG002](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng002)) ([A1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU002%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Enviar-Conte%C3%BAdo-Categoria-Restaurante#a1-o-usu%C3%A1rio-clica-no-bot%C3%A3o-cancelar))

P3. O usuário preenche as informações.  
    
P4. O usuário requisita o envio do parecer.  ([RNG006](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng006))  

P5. O sistema valida se já foi enviado algum parecer por aquele usuário no dia.  ([E1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU002%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Enviar-Conte%C3%BAdo-Categoria-Restaurante#e1-o-usu%C3%A1rio-tenta-enviar-mais-de-um-parecer-por-dia))

P5. O sistema exibe mensagem de confirmação. ([MSG001](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg001))  

P6. O caso de uso volta para o caso de uso base em {O usuário seleciona uma categoria}.


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 O usuário clica no botão cancelar.  

A1.1. O usuário clica no botão cancelar do formulário. ([IV005](https://eng-sw.github.io/es1-ds3-gruposemnome/enviarMaterialRestaurante.html))  

A1.2. O sistema exibe uma mensagem de confirmação. ([MSG006](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg003))  

A1.3. O caso de uso se encerra.  

## Fluxos de Exceção:  

### E1. O usuário tenta enviar mais de um parecer por dia.  

E1.1 Em P5 o sistema valida se aquele usuário já enviou algum parecer no dia.  

E1.2 O sistema envia uma mensagem de erro ao usuário. ([MSG004](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg004))  

E1.3 O caso de uso se encerra.  
