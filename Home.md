# 🚌 Bus Tracker Genérico 🚌
## Introdução
### Finalidade
A finalidade deste software é a de possibilitar que qualquer individuo com acesso a internet consiga visualizar as rotas e horários de cada linha de ônibus de forma mais interativa.

### Escopo
Atualmente o escopo se limita a cidade de Cascavel e todas as suas linhas de ônibus.

## Representação de Arquitetura
A arquitetura do BTG é um MVC, sendo a view uma single page application (SPA) feita em react; e o controller e model uma API REST feita em Node.js, fornecendo todos os dados necessários para a view. O banco de dados de escolha foi o mongoDB. A arquitetura é bem simples, pois só há um modelo no banco. Há imagem abaixo ilustra a arquitetura. A view foi simplificada para "React Components" pois ela é complexa o suficiente para gerar outro diagrama interno.
![image](https://user-images.githubusercontent.com/28989384/71098381-644d0d80-2190-11ea-8524-89937c1f59b9.png)

## Objetivos de Arquitetura e Restrições
O objetivo da arquitetura é ser flexível o suficiente para comportar todas as linhas de ônibus diferentes, utilizando o mesmo modelo de base. A escolha de uma API REST como back end é de possibilitar que outras pessoas que queiram trabalhar com os nossos dados possam usufruir deles, pois são abertos.

## Visualização de Casos de Uso
Existem somente dois casos de uso para a aplicação, considerando que o usuário não use os serviços da API diretamente, e sim da página web. Eles são:
- Visualizar Rotas
- Visualizar Horários

### Visualizar Rotas
1. Usuário quer visualizar a rota de uma determinada linha
2. Na barra lateral o botão mapa precisa estar selecionado
3. Ele procura a linha na barra lateral, usando o campo de busca
4. Após encontro-la, é necessário clica-la e a assim a rota pode ser visualizada no mapa.

### Visualizar Horários
1. Usuário quer visualizar o horário de uma determinada linha
2. Na barra lateral ele seleciona o botão Horário
3. Ele procura a linha na barra lateral, usando o campo de busca
4. Após encontro-la, é necessário clica-la e a assim o horário da linha pode ser visualizado na tabela ao lado.

## Visualização do Processo
A design do BTG é simples e intuitivo. Basta o usuário selecionar a linha e a funcionalidade que deseja usar. É possível dar zoom no mapa usando o *scroll* do mouse alem de arrasta-lo para qualquer direção, já visualização dos horários é estática. O usuário ainda pode filtrar a linha que ele deseja utilizando-se da barra de pesquisa.

## Visualização da Implantação
O BTG é um serviço web que pode ser acessado por qualquer navegador que possua internet. O Babel incluso no pacote do React cuida para que ele esteja disponível para a maior quantidade possível de navegadores, dos mais antigos aos mais novos.

## Tamanho e Desempenho
O BTG é um ferramenta onde o desempenho é afetado pela conexão da internet do usuário, devidos as requisições HTTP realizadas para obter os dados. Porém uma vez que a pagina é carregada, os dados são armazenados em cache, e as funcionalidades de busca e visualização dos dados podem ser utilizadas, mesmo que o aparelho perca a conexão com a rede. 