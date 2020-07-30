
### Vista do globo
A  **vista  do  globo**  é  a  vista  por  defeito  da  aplicação  que  é  no  fundo  uma  réplica  digital  da superfície da Terra com imagens de alta resolução e dados do terreno.  É adicionada ao sistema a partir do Viewer ao qual é atribuído um container que o React é responsável por renderizar.  O Viewer desta vista guarda todo o conteúdo inerente, e.g. entidades, primitivas, tempo. Esta vista permite às aplicações associar de forma eficiente um objecto a uma localização, que pode variar ao longo do tempo. No caso da aplicação Coral esta vista permite identificar a localização dos AUVs disponíveis, assim como, as localizações das embarcações em tempo real ou em modo previsão quando a opção AIS está ativa. Permite também a visualização de camadas de dados de ambiente georeferenciadas quando estas são ativadas pelo utilizador na opção Environment do menu.

![salinity](https://user-images.githubusercontent.com/17862764/88907219-4b412a80-d250-11ea-9627-7f130ce88774.png)




### Vista Subaquática
A **vista subaquática** fica visível quando o utilizador escolhe um dos AUVs disponíveis e é através dela que é possível visualizar diversos dados em 3D. Esta vista é criada a partir da vista do globo, no qual é alterada a posição da câmara do Viewer para ficar numa posição favorável a monitorizar o AUV e o seu percurso.  Além da translação da câmara, é adicionada a entidade AUV, assim como as primitivas dos ladrilhos de batimetria e os modelos 3D de naufrágios (ou as suas localizações) segundo o processo descrito nos componentes respetivos.  Nesta vista o utilizador pode esticar a altura dos tiles de batimetria para perceber melhor o seu relevo, e/ou ativar os efeitos de água no menu para uma visão subaquática mais realista.  

![wrecks3d](https://user-images.githubusercontent.com/17862764/88907226-4d0aee00-d250-11ea-9df4-56c339233a13.png)



### Vista de cima
De forma a permitir ao utilizador combinar a visualização subaquática 3D com os dados recebidos em 2D foi adicionada esta **vista de cima**. Igualmente como a vista do globo é adicionada ao sistema a partir de um viewer do CesiumJS, atribuído um container localizado no canto superior esquerdo da visualização, que gere também o seu próprio conteúdo.  Contém ainda um menu, no qual o utilizador pode escolher que camada de dados a aplicar a esta vista. Assim,  além  de  permitir  a  monitorização  do  AUV  na  vista  em  3D  subaquática,  também  é possível visualizar a localização do mesmo e o seu percurso na vista de cima. Ao aliar o mapa 2D desta vista com a sinalização e/ou modelos 3D de naufrágios, é possível a partir do AUV e do seu percurso, visualizar de uma perspectiva diferente e relacionar melhor as distâncias tendo em conta as posições dos naufrágios. 

![withoutZexagerration](https://user-images.githubusercontent.com/17862764/88907358-6f047080-d250-11ea-9e4e-f6a340cb779d.png)
