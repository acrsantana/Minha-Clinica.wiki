Por se tratar de um projeto com objetivo educacional, o mesmo não tem compromisso de atender a todos os contextos existentes em uma clínica. Alguns contextos importantes foram mapeados, e estão representados na figura abaixo:<BR>

![Dominios e Subdominios](https://user-images.githubusercontent.com/78309926/223740411-33446424-a5ca-48cd-bc3a-1d37d0a8f8e8.png)

O contexto de atendimento médico é o contexto básico dentro da clínica, pois se trata do contexto responsável pela prestação do serviço e realização do negócio. É o contexto principal e merece atenção especial, pois se trata do core business da empresa. Junto a ele temos alguns contextos de suporte, que servem de apoio ao negócio. Eles são contextos importantes e auxiliam nas tarefas periféricas necessárias para a boa condução do negócio. Como principal exemplo temos o contexto de marcação de consultas, responsável pelo agendamento do serviço que deve ser realizado.<BR>
Além disso, temos alguns contextos genéricos como o de notificação e o de autenticação, que são importantes mas não faz parte do negócio.<BR>

Para este desenvolvimento foram pensados os seguintes relacionamentos entre os contextos:<BR>

![Mapa de Contexto](https://user-images.githubusercontent.com/78309926/223742133-98e9ea92-1954-4daa-bae5-83fbbb60b076.jpg)

Dentro dos contextos diretamente ligados ao negócio, utilizamos Customer/Suppliere Open Host Service (OHS) / Published Language (PL) como modelos de comunicação, e para os contextos genéricos criamos uma camada anticorrupção entre os contextos para desacoplar o negócio dos serviços utilitários.