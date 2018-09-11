# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Usuário]-(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante),(Enviar Conteúdo Categoria Restaurante)^(<<abstract>> Enviar Conteúdo)"/>  

Resumo: resumo do caso de uso.  

Tipo: Abstrato  

**Atores**:  
 
* Primário: Usuário  

* Secundário: -  

# Fluxo Principal de Eventos:  

P1. O usuário solicita enviar parecer.

P2. O sistema apresenta um menu estendido com categorias. ([IV001](https://eng-sw.github.io/es1-ds3-gruposemnome/homeOk), RNG001, MSG001)  
P3. {O usuário seleciona uma categoria}. //CONTINUA
P4. //O sistema apresenta um formulário para envio
P3. O usuário solicita enviar material.  

P4. O sistema redireciona o usuário para um formulário. (IV002, RNG002)  

P5. O usuário preenche as informações e seleciona a categoria. (A1)  

P6. O sistema valida as informações. (RNG003, MSG002)  

# Fluxos Alternativos:  

A1 Enviar material Categoria Restaurante  

A1.1. Em P5, o usuário preenche as informações e seleciona a categoria restaurante.  

A1.2. O sistema valida as informações. (RNG003, MSG002)  

A1.3. O caso de uso se encerra.  


A2. Título do fluxo.  

A2.1. Passo do fluxo alternativo.  

A2.2. Passo do fluxo alternativo.  

A2.3. Passo do fluxo alternativo.  

# Fluxos de Exceção:  

E1. Título do fluxo.  

E1.1. Passo do fluxo.  

E1.2. Passo do fluxo.  

E1.3. Passo do fluxo.  
