
O sistema lida e mostra diversos tipos de dados e por isso foi natural a sua divisão em componentes distintos. Isto, para além da possibilidade da reutilização dos componentes por cada uma das vistas, faz com que a aplicação seja extensível a futuros dados. Assim que se entra na aplicação é realizado um pedido HTTP ao servidor Ripples de forma a obter uma listagem dos veículos que estão disponíveis. A resposta, em formato JSON, contêm para cada um deles, entre outros, o nome, o tipo de veículo e também o plano que está a ser executado naquele momento. O ciclo de atualização da aplicação é constituído por um input handler que trata dos inputs do utilizador e chama as funções de atualização de cada um dos seus componentes.  Com isto, o estado da aplicação muda e o React trata da renderização tendo em conta o novo estado.

Para além dos inputs através do menu da aplicação existem os inputs através do controlo da animação e da timeline do próprio Cesium.  Alguns dos componentes, caso estejam ativos, são afetados por  eventuais inputs neste  controlador  ou pelo decorrer  da animação e,  por isso,  têm de ser atualizados em conformidade.   Assim,  sempre que um dos componentes é ativado pelo utilizador no menu principal são programadas funções para atualizar o componente em questão. Estas funções são chamadas através do método setInterval() do próprio JavaScript em intervalos especificados. 

![cycle](https://user-images.githubusercontent.com/17862764/88906198-0e286880-d24f-11ea-8dab-20cb60ee517a.png)
*ciclo principal*

* [AUV](https://github.com/anaezes/coral/wiki/AUV)
* [Batimetria](https://github.com/anaezes/coral/wiki/Batimetria)
* [Camadas de Ambiente](https://github.com/anaezes/coral/wiki/Camadas-de-Ambiente)
* [Tráfego de embarcações - Dados AIS](https://github.com/anaezes/coral/wiki/Tr%C3%A1fego-de-embarca%C3%A7%C3%B5es:-Dados-AIS)
* [Modelos de Naufrágios](https://github.com/anaezes/coral/wiki/Modelos-de-Naufr%C3%A1gios)