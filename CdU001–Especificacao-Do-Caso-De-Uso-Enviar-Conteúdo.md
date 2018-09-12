# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Usuário]-(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante),(Enviar Conteúdo Categoria Restaurante)^(<<abstract>> Enviar Conteúdo),(Enviar Conteúdo Categoria Restaurante)>(Gerar Alerta de Email)"/>  

**Resumo**: Especificação de caso de uso utilizado para enviar um parecer sobre um dos temas abordados no blog(Restaurantes , Pontos Turísticos e Filmes)

**Tipo**: Abstrato  

**Atores**:  
 
* Primário: Usuário  

* Secundário: -  

# Fluxo Principal de Eventos:  

P1. O usuário solicita enviar parecer. 

P2. O sistema apresenta um menu estendido com categorias. ([IV001](https://eng-sw.github.io/es1-ds3-gruposemnome/homeOk), [RNG001](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng001))  

P3. {O usuário seleciona uma categoria}.  

P4. O sistema requisita envio de conteúdo. (inclui [CdU003 - Especificação do Caso de Uso Gerar Alerta](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU003-%E2%80%93Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-Gerar-Alerta))([E1](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/CdU001%E2%80%93Especificacao-Do-Caso-De-Uso-Enviar-Conte%C3%BAdo#e1-o-usu%C3%A1rio-informa-dados-inv%C3%A1lidos))

P5. O sistema exibe mensagem de confirmação. ([MSG001](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg001))

P5. O caso de uso se encerra.
  

# Fluxos Alternativos:  
### A1 O usuário clica no botão cancelar.  

A1.1. O usuário clica no botão cancelar do formulário. ([IV005](https://eng-sw.github.io/es1-ds3-gruposemnome/enviarMaterialRestaurante.html))  

A1.2. O sistema exibe uma mensagem de confirmação. ([MSG003](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg003))  

A1.3. O caso de uso se encerra.

# Fluxos de Exceção:  

### E1. O Usuário informa dados inválidos.

E1.1. Em P4 o sistema requisita o envio de conteúdo.

E1.2. O sistema verifica os dados preenchidos e imprime uma mensagem. ([RNG005](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#rng005))([MSG002](https://github.com/eng-sw/es1-ds3-gruposemnome/wiki/regras_mensagens#msg002))

E1.3. O sistema requisita os dados novamente.

E1.4. O caso de uso volta para o caso de uso base em {O usuário requisita o envio de conteúdo}

