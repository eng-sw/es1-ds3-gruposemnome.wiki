# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Ator Primário]-(Caso de Uso)"/>

*Resumo*: resumo do caso de uso.  
*Tipo*: Concreto / Abstrato  
*Atores*:  
 - Primário: Definir o ator primário  
 - Secundário: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O ator solicita alguma coisa.  
P2. O sistema apresenta as opções de consulta e alteração. ([IV001](./prototipos#iv001), [RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001) )   
P3. O ator escolhe a opção de consulta. ([A1](#a1))   
P4. ...


1.1 Enviar Material (abstrato)
Fluxo Básico
1. O usuário solicita envio de material.
2. O sistema solicita os dados do material.
3. {usuário seleciona categoria}
4. 
1.2.  Enviar material categoria ponto turístico (concreto) 
Em {usuário seleciona categoria}
3.1.  O sistema solicita localização.
3.2.  O usuário informa localização.
3.3.  O caso de uso retorna ao caso de uso base em {usuário seleciona categoria}.

1.3 Enviar material categoria filmes(concreto)
Em {usuário seleciona categoria}
3.1 O sistema solicita categoria do filme
3.2 Usuário informa a categoria do filme
3.3 Caso de uso retorna ao caso de uso base em {usuário seleciona categoria}.

1.4 Enviar material categoria Restaurante(concreto)
Em {usuário seleciona categoria}
3.1 O sistema solicita nome do restaurante
3.2 O usuário informa o nome do restaurante 
3.3  O caso de uso retorna ao caso de uso base em {usuário seleciona categoria}.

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

### E1. Título do fluxo.  
E1.1. Passo do fluxo.  
E1.2. Passo do fluxo.  
E1.3. Passo do fluxo.