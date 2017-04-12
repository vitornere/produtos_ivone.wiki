# Documento de Requisitos

## 1. Introdução
### 1.1. Finalidade
O objetivo deste documento é registrar os requisitos do sistema, sendo as _user_ _stories_ que fazem parte do escopo do nosso projeto.

## 2. Requisitos do sistema
### 2.1. User Stories

|  ID | Estórias de Usuário  | Prioridade  |
|---|---|---|
| US01  |  Eu como Visitante gostaria de visualizar todas as revistas |   |
| US02  |  Eu como Visitante gostaria de entrar em contato com o dono para poder receber um convite para acesso |   |
| US03  |  Eu como Convidado gostaria de poder criar uma conta para poder ter acesso aos pedidos |   |
| US04  |  Eu como Usuário gostaria de visualizar o conteúdo de uma revista |   |
| US05  |  Eu como Usuário gostaria de registrar o pedido de produtos durante a leitura de uma revista |   |
| US06  |  Eu como Usuário gostaria de editar meu perfil |   |
| US07  |  Eu como Usuário gostaria de visualizar meus pedidos |   |
| US08  |  Eu como Administrador gostaria de adicionar uma revista |   |
| US09  |  Eu como Administrador gostaria de atualizar uma revistas |   |
| US10  |  Eu como Administrador gostaria de remover uma revista |   |
| US11  |  Eu como Administrador gostaria de visualizar os pedidos |   |
| US12  |  Eu como Administrador gostaria de baixar os pedidos por ordem de revista |   |
| US13  |  Eu como Administrador gostaria de enviar um convite que permite a partir de um e-mail criar uma nova conta |   

## 2.2. Regras de negócio

| ID  | Regra de Negócio  |  Vínculo |
|---|---|---|
| RN01  | O sistema deve ser de fácil utilização, autoexplicativo e deve ser intuitivo para que o usuário esteja apto a usá-lo no primeiro contato com a plataforma.  |  Todo o sistema |
| RN02  | O sistema deve manter os dados salvos em uma memória para caso ocorra um erro no sistema, os dados digitados não sejam perdidos. Caso uma falha ocorra, o sistema deve estar apto para utilização em no máximo 1 dia. O sistema deve ficar disponível pelo menos 21 horas por dia (06:00 as 00:00).  |  Todo o sistema |
| RN03  | O sistema deve levar no máximo 3 segundos para RESPONDER uma requisição.  |  Todo o sistema |
| RN04  | O sistema deve ser Web e deve funcionar no Google Chrome Versão 43.0.2357.81 e no Mozilla Firefox Versão 35.0.1 ou versões superiores a estas.  |  Todo o sistema |
| RN05  | O sistema deve ser desenvolvido em Python Django.  |  Todo o sistema |
| RN06  | O sistema deve se comunicar com o banco de dados PostGress para o registro das informações.  |  Todo o sistema |
| RN07  | O sistema deverá registrar os dados dos clientes de maneira sigilosa para garantir a privacidade dos mesmos.  |  Todo o sistema |
| RN08  | O sistema deverá possuir dois níveis de acesso:
*Administrador: Pode adicionar, atualizar ou excluir uma revista. Visualizar os pedidos do mês, dos últimos 3 meses, do ano atual e/ou todos. Gerar um relatório em PDF de alguma visualização.
*Cliente: Pode visualizar as revistas disponíveis. Criar, visualizar, editar e excluir seus pedidos. Efetuar o pagamento de um pedido.
  |  Todo o sistema |
| RN09  | O sistema deverá ter um painel de controle contendo todas funcionalidades de Administrador  |  Todo o sistema |
| RN10  | O cadastro para o sistema não será aberto, somente para convidados a partir de um e-mail.  |  Todo o sistema |
| RN11  | O convite enviado por email, irá conter um link com um hash criado a partir do email da pessoa, onde redireciona para uma página que valida o hash e permite a conta a ser criada  |  US14  |
