## Introdução ao turtlesim

O código desenvolvido neste estudo de caso pode ser encontrado em [github.com/CSS-UnB/ros-works-turtlesim](https://github.com/CSS-UnB/ros-works-turtlesim)

A programação em linguagem Python é gerenciada pelo pacote *rospy*. Nesta página propõe-se uma forma de interagir com o simulador [turtlesim](http://wiki.ros.org/turtlesim) a partir de nós publisher e subscriber em Python.

### Iniciar turtlesim
Uma vez instalado o ROS em seu sistema, tanto o pacote rospy, como o turtlesim devem estar instalados por padrão.
Para iniciar o simulador turtlesim são necessárias 2 janelas de terminal abertas. 
Em uma delas, execute o comando:

``` bash
$ roscore
```

Este comando prepara o seu computador para as interfaces do ROS.
Então, no outro terminal, compile o pacote turtlesim e chame o simulador:

``` bash
$ rosmake turtlesim
$ rosrun turtlesim turtlesim_node
```

Ao final destes comandos, uma janela  de cor azul com uma tartaruga no centro devem estar visíveis.

### Tópicos e Mensagens

O modelo da tartaruga foi projetado de forma a escutar um tópico ROS denominado _turtle1/cmd_vel_ que define as velocidades linear e angular da tartaruga na tela.
Para interagir com este tópico, é necessário publicar uma mensagem de determinado tipo.
O tipo de mensagem recebido, ou publicado por qualquer tópico pode ser visualizado a partir do comando no terminal:

``` bash
$ rostopic info /turtle1/cmg_vel
```

A chamada deste comando deve informar-lhe que o tipo de mensagem esperado pelo tópico.
Nesse caso é o _geometry_msgs/Twist_.
Após uma olhada na [documentação](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html) da mensagem, é possível perceber que ela possui dois campos: Twist.linear e Twist.angular, que representam as velocidades linar e angular da tartaruga.

### Movimentação em Python

#### Imports

Primeiramente, em nosso código Python, é necessário realizar as chamadas:

``` python
import rospy
from geometry_msgs.msg import Twist
```
Neste trecho, realiza-se o import do pacote rospy, para gerenciar a interface ROS e Python, e a declaração do tipo de mensagem que será utilizado: _geometry_msgs/Twist_.

#### Criação Nó e Publisher

Para comunicar-se com o tópico de velocidade do simulador, é necessário criar um objeto *Publisher*, capaz de publicar mensagens para o tópico _/turtle1/cmg_vel_. 
Dessa forma, podemos complementar o código da seguinte maneira:

``` python
rospy.init_node ('pub_vel')
pub = rospy.Publisher('turtle1/cmd_vel', Twist, queue_size = 1)
```

A chamada rospy.init_node inicializa um novo nó ROS no sistema. O nóque estamos desenvolvendo será referido pelo nome _pub_vel_. Vale mencionar que não podem estar em execução nós de mesmo nome. 
Em seguida, cria-se o objeto _pub_ como publisher para o tópico de velocidade. Note que também é necessário declarar a classe de mensagem que será enviada e o tamanho do buffer de mensagens adimitido.

#### Publicar Velocidade

Em seguida, resta definir quais velocidades serão enviadas ao simulador.
Esta operação pode ser realizada em uma função, que recebe o valor de velocidade e o objeto publisher como parâmetros.

``` python
def move_angular(vel, pub):
    vel_msg = Twist()
    vel_msg.angular.z = vel
    pub.publish(vel_msg)
```

Realiza-se a chamada de uma variável auxiliar do tipo Twist, _vel_msg_, para armazenar a informação de velocidade angular que será enviada ao turtlesim. Embora este exemplo refira-se ao movimento de rotação da tartaruga, funções semelhantes podem movimentá-la linearmente.

#### Loop Principal

Por fim, resta criar o loop principal do programa.

 ``` python
rate = rospy.Rate(10)
while not rospy.is_shutdown():
    move_angular(1, pub)
    rate.sleep()
```

Neste caso, o loop consiste em publicar a velocidade de rotação 1 metro por segundo com a frequência definida por _rate_.

#### Loop Principal

Para executar o programa, os seguintes comandos devem ser seguidos:

``` bash
python turtesim_control.py
```

#### Loop de Movimentação
Observou-se que o turtlesim necessita de comandos sequenciais para realizar sua movimentação. Portanto, precisa-se criar um loop de publish para que o movimento seja realizado.

``` python
def waituntill (time, pub, vel_msg):
    now = rospy.get_time()
    finish = now + time

    while now < finish:
        #rospy.loginfo("loop")
        pub.publish(vel_msg)
        now = rospy.get_time()
```
### Observações sobre a malha aberta
Observou-se que o modelo do simulador não é ideal e possui um erro associado à cinemática do ambiente. Foi feito um controlador de velocidade angular de malha aberta e os resultados de erro associado podem ser encontrados abaixo:

* goal_theta = 1.570796 rad
*     w = 0.02 | e_theta = 0.002964
*     w = 0.05 | e_theta = 0.009204
*     w = 0.10 | e_theta = 0.019603
*     w = 0.50 | e_theta = 0.077204
*     w = 1.00 | e_theta = 0.125203
*     w = 5.00 | e_theta = 0.909204
*     w = 10.0 | e_theta = 1.469203
