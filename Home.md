# 🚌 Bus Tracker Genérico 🚌
## Introdução
### Finalidade

Este documento fornece uma visão arquitetural abrangente do sistema, usando diversas visões de arquitetura para representar diferentes aspectos do sistema. Ele pretende capturar e transmitir as decisões arquiteturas significativas que foram tomadas em relação ao sistema.

### Escopo
O Documento da Arquitetura de Software se aplica ao Sistema de Paginação de Esportes Universitários que será desenvolvido pela Integração do Contexto.

## Representação de Arquitetura
A arquitetura construída para o vgit é semelhante ao MVC convencional, com model, view e interface, porém com algumas alterações para se adequar melhor ao sistema em si.

## Objetivos de Arquitetura e Restrições
O objetivo da arquitetura usada/construída é suprir todas as funcionalidade inicialmente planejadas para o sistema, que inclui as funcionalidade implementadas do git. Devido a cada funcionalidade do sistema ser auto-contida, tirando o log, todas essas funcionalidade podem ser colocadas em uma mesma classe, sendo apenas funções dessa classe. A única exceção é o log e as exceções(que são universais para todas as funções), essas foram colocadas em classes separadas devido a essa maior relação com as funções da classe repository(a qual contém as funcionalidade implementadas).

## Visualização de Casos de Uso
Devido a grande similaridade entre cada processo de cada função do sistema, um caso de uso geral foi criado, o qual abrange todos os casos de uso, com algumas particularidade para cada um deles.

### Descrições Significativas de Caso de Uso

## Visão Geral
