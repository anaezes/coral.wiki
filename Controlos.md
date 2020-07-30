
Através do **menu** da aplicação o utilizador pode escolher que tipo de dados quer aceder, desde monitorizar o AUV em tempo real, ver dados relacionados com o tráfego de embarcações ou escolher camadas de dados ambientais para aplicar ao globo.  No caso de escolher um AUV para monitorizar o menu é alterado e apenas são mostradas as acções disponíveis na vista subaquática:  mostrar efeitos de água, exagero do relevo da batimetria ou voltar à vista do globo. Para a construção do menu foi utilizado a biblioteca [react-dat-gui](https://github.com/claus/react-dat-gui).

![menu](https://user-images.githubusercontent.com/17862764/88906986-02897180-d250-11ea-8c67-0f78678bdc8d.png)

O [Viewer](https://cesium.com/docs/cesiumjs-ref-doc/Viewer.html) do CesiumJS fornece uma interface para o **Controlos de Tempo e Animação**.  Este widget da [animação](https://cesium.com/docs/cesiumjs-ref-doc/Animation.html) contem botões para play, pause e reverse, assim como a hora e data atuais.  Junto com estes componentes existe um shuttle ring para controlar a velocidade da animação.  Por sua vez a [timeline](https://cesium.com/docs/cesiumjs-ref-doc/Timeline.html) indica a hora atual e permite que o utilizador deslize para um tempo em específico. O tempo na aplicação pode assumir três formas distintas: passado, atual e futuro.  Por isso, junto aos widgets de controlo do tempo é mostrada essa informação ao utilizador, que varia entre forecast, real-time e replay.


![animationTimeControl](https://user-images.githubusercontent.com/17862764/88906990-03220800-d250-11ea-8a59-49a9e6db3573.jpg)
