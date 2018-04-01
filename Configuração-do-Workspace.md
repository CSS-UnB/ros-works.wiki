### Configurar seu Workspace

Por padrão, workspaces ROS são criados no diretório home/ (também chamado ~/) do Ubuntu.
Escolhemos chamá-lo: ros_works_ws. Dentro dele, a única pasta exigida para criação de um workspace é a pasta src/.
Podemos criá-los pelos seguintes comandos no terminal:

```(bash)
cd ~
mkdir ros_works_ws
cd ros_works_ws
mkdir src/
```

Em seguida, inicializamos o workspace pelo seguinte comando:

```(bash)
catkin init
```
Caso encontre um erro, certifique-se de ter instalado os [pré-requisitos](https://github.com/CSS-UnB/ros-works/wiki/Primeiros-Passos#pr%C3%A9-requisitos).

### Adicionando Pacotes Existentes

Para importar um pacote já existente no nosso git, basta clonar ele para sua pasta src com o seguinte comando:

 ```(bash)
cd src
git clone [link_repositorio]
```

Em seguida, deve-se compilar o workspace:

```(bash)
catkin build
```

Por fim, carregue as variáveis locais do workspace no sistema. Para isso, acesse a pasta devel, localizada no root do workspace e execute o seguinte comando:

```(bash)
source setup.bash
```

### Referências
* http://wiki.ros.org/PyStyleGuide
* http://duckietown.mit.edu/media/pdfs/1rpRisFoCYUm0XT78j-nAYidlh-cDtLCdEbIaBCnx9ew.pdf
* http://wiki.ros.org/BestPractices
* https://github.com/ethz-asl/ros_best_practices/wiki
