# Desafio Backend - Processamento de Arquivos CNAB

Projeto desenvolvido para prática de Java, seguindo a playlist [Da Arquitetura ao Deploy](https://www.youtube.com/playlist?list=PLiFLtuN04BS1c-JvhKFxYyeD-GVtnwUcx), que apresenta a resolução completa de um desafio de vaga, cobrindo desde a arquitetura da solução até o seu deploy.

## Sobre o Projeto

Este projeto implementa uma solução para processamento de arquivos CNAB (Centro Nacional de Automação Bancária), permitindo a importação, validação e processamento de transações financeiras de forma eficiente e confiável.

## Desafio Original

O desafio foi proposto pela Pagnet e pode ser consultado no repositório oficial:
- [Desafio Backend Pagnet](https://github.com/Pagnet/desafio-back-end/blob/master/README.md)

## Repositório de Referência

A implementação segue o repositório da instrutora Giuliana Bezerra:
- [desafio-backend-pagnet](https://github.com/giuliana-bezerra/desafio-backend-pagnet)

## Tecnologias Utilizadas

### Backend
- **Spring Boot** - Framework principal para desenvolvimento da aplicação
- **Spring MVC** - Gerenciamento de requisições HTTP e APIs REST
- **Spring Data JDBC** - Acesso e manipulação de dados no banco
- **Spring Batch** - Processamento em lote de arquivos CNAB
- **MySQL** - Banco de dados relacional

### Frontend
- **Vite** - Build tool e servidor de desenvolvimento
- **React** - Biblioteca para construção da interface
- **Tailwind CSS** - Framework CSS para estilização

## Decisões de Arquitetura

### Controle de Unicidade
O controle de unicidade das transações é feito por arquivo CNAB, garantindo que o processamento das transações seja executado apenas uma vez por arquivo.

### Nomenclatura de Arquivos
O arquivo CNAB deve ser nomeado com um **id único** ou **timestamp**, pois este nome será utilizado como parâmetro do job e o arquivo só pode ser importado uma única vez.

### Validação de Arquivos
- Caso seja informado um arquivo já importado anteriormente, uma mensagem de erro será retornada ao usuário
- Esta validação previne processamento duplicado e garante a integridade dos dados

### Tratamento de Erros e Restart
Caso ocorra erro durante o processamento:
- É possível submeter o mesmo arquivo múltiplas vezes
- O job será reiniciado de onde parou (restart capability)
- Garante resiliência no processamento de grandes volumes

### Otimização de Performance
Para arquivos muito grandes, é possível utilizar uma estratégia de **particionamento no job**, distribuindo o processamento e melhorando significativamente a performance da aplicação.

## Recursos da Aplicação

- ✅ Upload de arquivos CNAB
- ✅ Validação de formato e unicidade
- ✅ Processamento em lote (batch)
- ✅ Controle de transações
- ✅ Interface web para visualização
- ✅ Tratamento de erros e restart automático
- ✅ Suporte a arquivos grandes com particionamento

## Referências

- [Playlist: Da Arquitetura ao Deploy](https://www.youtube.com/playlist?list=PLiFLtuN04BS1c-JvhKFxYyeD-GVtnwUcx)
- [Repositório do Desafio Original - Pagnet](https://github.com/Pagnet/desafio-back-end/blob/master/README.md)
- [Repositório de Referência - Giuliana Bezerra](https://github.com/giuliana-bezerra/desafio-backend-pagnet)

---

**Objetivo:** Projeto educacional para prática e aprofundamento em Java, Spring Framework e arquitetura de software.