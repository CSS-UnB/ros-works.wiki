## Primeiros Passos

A versão LTS Robotic Operational System (ROS) atualmente é a Kinectic (09/2017).
Este guia basea-se, portanto na instalação e primeira execução da distribuição [ROS Kinectic](http://wiki.ros.org/kinetic/Installation/Ubuntu).
Caso deseje aventurar-se na versão mais recente, o ROS Lunar, começe por [aqui](http://wiki.ros.org/lunar/Installation).

### Hardware Setup

#### Ubuntu

Os único sistemas operacionais compatíveis com o ROS (Oficialmente) são o Ubuntu e o Debian.
Recomenda-se a instalação do Ubuntu xenial, também LTS.
Sua imagem pode ser baixada no [site oficial](https://www.ubuntu.com/download/desktop).
Pode ser instalado diretamente no PC, ou em uma máquina virtual (VM).

* obs: Existem VMs pré configuradas para o ROS Kinectic. Uma delas é recomendada pela [ros-industrial](https://github.com/ros-industrial/industrial_training/wiki/PC-Setup---ROS-Kinetic).

### Instalação ROS Kinectic

A documentação oficial ROS apresenta um guia de instalação completo para o Ubuntu.
Seguindo as orientações [desta](http://wiki.ros.org/kinetic/Installation/Ubuntu) página (com uma boa conexão de internet) leva à instalação em alguns minutos. 

### Pré-Requisitos

Conforme orientado pelas boas práticas do grupo de pesquisa ETHZ — Autonomous Systems Lab ([link](https://github.com/ethz-asl/ros_best_practices/wiki)), utiliza-se como padrão no ROS-Works a ferramenta [catkin-tools](https://catkin-tools.readthedocs.io/en/latest/) para gerenciamento e compilação de pacotes.

Para instalá-la:
```(bash)
sudo apt-get update
sudo apt-get install python-catkin-tools
```
Seus comandos fundamentais serão explorados a seguir.

### Próximos Passos (ROS-Works)

#### Configurar seu Workspace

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
Caso encontre um erro, certifique-se de ter instalado os pré-requisitos.

#### Criação de Pacotes

A criação de pacotes a partir da ferramenta catkin-tools pode ser realizada de maneira bem direta.
A partir da chamada:
```(bash)
cd ~/ros_works_ws/src/
catkin create pkg [PKG_NAME]
```
Em que [PKG_NAME] é o nome do pacote a ser criado.
É criada, então, uma pasta de nome [PKG_NAME] com dois arquivos padrão:

* package.xml
* CMakeLists.txt

Esses arquivos contêm informação essencial para a compilação e funcionamento adequados do pacote.

#### package.xml
Este arquivo contêm as definições básicas do pacote.
Algumas delas podem ser preenchidas automaticamente a partir da chamada padrão do projeto ROS-Works:
```(bash)
catkin create pkg [PKG_NAME] --maintainer CSS-UnB ieee.css.unb@gmail.com --license MIT --rosdistro kinetic
```
Note que, ao criar um pacote pelo comando acima, algumas informações do arquivo package.xml já se encontrarão preenchidos.
Ainda é necessário adicionar as dependências particulares deste pacote, como por exemplo:
* roscpp (C++ ROS)
```(bash)
<depend>roscpp</depend>
```
* rospy (Python ROS)
```(bash)
<depend>rospy</depend>
```
* gtest (C++ Unit-Testing)
```(bash)
<test_depend>gtest</test_depend>
```
Outros exemplos encontram-se comentados no arquivo package.xml.

