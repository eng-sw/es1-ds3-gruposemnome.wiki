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
## Fluxo Principal de Eventos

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
