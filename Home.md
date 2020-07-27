
## O que é o Coral ? 

O Coral é uma aplicação Web que permite visualizar e combinar diversos dados marinhos reais em tempo real oriundos de diversas fontes, entre os quais dados AIS, dados de ambiente e dados de AUVs. Especialmente desenvolvida para planeamento e supervisão de veículos autónomos, usa  tecnologias como [React](https://reactjs.org/), [CesiumJS](https://cesium.com/cesiumjs/), [Three.js](https://threejs.org/) e [Node.js](https://nodejs.org/en/).

### Controlos
Através do **menu** da aplicação o utilizador pode escolher que tipo de dados quer aceder, desde monitorizar o AUV em tempo real, ver dados relacionados com o tráfego de embarcações ou escolher camadas de dados ambientais para aplicar ao globo.  No caso de escolher um AUV para monitorizar o menu é alterado e apenas são mostradas as acções disponíveis na vista subaquática:  mostrar efeitos de água, exagero do relevo da batimetria ou voltar à vista do globo. Para a construção do menu foi utilizado a biblioteca [react-dat-gui](https://github.com/claus/react-dat-gui).

O [Viewer](https://cesium.com/docs/cesiumjs-ref-doc/Viewer.html) do CesiumJS fornece uma interface para o **Controlos de Tempo e Animação**.  Este widget da [animação](https://cesium.com/docs/cesiumjs-ref-doc/Animation.html) contem botões para play, pause e reverse, assim como a hora e data atuais.  Junto com estes componentes existe um shuttle ring para controlar a velocidade da animação.  Por sua vez a [timeline](https://cesium.com/docs/cesiumjs-ref-doc/Timeline.html) indica a hora atual e permite que o utilizador deslize para um tempo em específico. O tempo na aplicação pode assumir três formas distintas: passado, atual e futuro.  Por isso, junto aos widgets de controlo do tempo é mostrada essa informação ao utilizador, que varia entre forecast, real-time e replay.


### Vistas
### Vista do globo
A  **vista  do  globo**  é  a  vista  por  defeito  da  aplicação  que  é  no  fundo  uma  réplica  digital  da superfície da Terra com imagens de alta resolução e dados do terreno.  É adicionada ao sistema a partir do Viewer ao qual é atribuído um container que o React é responsável por renderizar.  O Viewer desta vista guarda todo o conteúdo inerente, e.g. entidades, primitivas, tempo. Esta vista permite às aplicações associar de forma eficiente um objecto a uma localização, que pode variar ao longo do tempo. No caso da aplicação Coral esta vista permite identificar a localização dos AUVs disponíveis, assim como, as localizações das embarcações em tempo real ou em modo previsão quando a opção AIS está ativa. Permite também a visualização de camadas de dados de ambiente georeferenciadas quando estas são ativadas pelo utilizador na opção Environment do menu.

### Vista Subaquática
A **vista subaquática** fica visível quando o utilizador escolhe um dos AUVs disponíveis e é através dela que é possível visualizar diversos dados em 3D. Esta vista é criada a partir da vista do globo, no qual é alterada a posição da câmara do Viewer para ficar numa posição favorável a monitorizar o AUV e o seu percurso.  Além da translação da câmara, é adicionada a entidade AUV, assim como as primitivas dos ladrilhos de batimetria e os modelos 3D de naufrágios (ou as suas localizações) segundo o processo descrito nos componentes respetivos.  Nesta vista o utilizador pode esticar a altura dos tiles de batimetria para perceber melhor o seu relevo, e/ou ativar os efeitos de água no menu para uma visão subaquática mais realista.  

### Vista de cima
De forma a permitir ao utilizador combinar a visualização subaquática 3D com os dados recebidos em 2D foi adicionada esta **vista de cima**. Igualmente como a vista do globo é adicionada ao sistema a partir de um viewer do CesiumJS, atribuído um container localizado no canto superior esquerdo da visualização, que gere também o seu próprio conteúdo.  Contém ainda um menu, no qual o utilizador pode escolher que camada de dados a aplicar a esta vista. Assim,  além  de  permitir  a  monitorização  do  AUV  na  vista  em  3D  subaquática,  também  é possível visualizar a localização do mesmo e o seu percurso na vista de cima. Ao aliar o mapa 2D desta vista com a sinalização e/ou modelos 3D de naufrágios, é possível a partir do AUV e do seu percurso, visualizar de uma perspectiva diferente e relacionar melhor as distâncias tendo em conta as posições dos naufrágios. 

[Componentes](https://github.com/anaezes/coral/wiki/Componentes)

