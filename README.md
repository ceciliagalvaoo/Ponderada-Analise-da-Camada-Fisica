# Relatório Técnico

**Análise do Comportamento da Camada Física em Redes com Hub e Switch**

## 1. Introdução

Este relatório apresenta a construção e a análise de dois cenários experimentais desenvolvidos no **Cisco Packet Tracer**, com o objetivo de validar a compreensão do funcionamento da **camada física da rede** e de seus impactos sobre a transmissão de dados. A análise concentra-se especialmente nos seguintes aspectos:

* tipos de cabeamento utilizados;
* impacto da topologia física;
* comportamento do meio compartilhado;
* propagação de sinais e PDUs (Protocol Data Units).

Foram comparados dois dispositivos de interconexão distintos — **hub** e **switch** — mantendo-se a mesma topologia física e o mesmo endereçamento IP, de modo a evidenciar exclusivamente as diferenças de comportamento na transmissão.

**Acesse o vídeo do experimento aqui:** [clique aqui](https://drive.google.com/file/d/1qlydkInXKFGw48jWSBcqs3fYIriZv5mn/view?usp=sharing)

## 2. Ferramenta e metodologia

Os experimentos foram realizados utilizando o **Cisco Packet Tracer**, um ambiente de simulação de redes que permite observar visualmente o tráfego de pacotes e o comportamento dos dispositivos de rede nas diferentes camadas do modelo OSI.

Em ambos os cenários, foram utilizados:

* computadores do tipo PC-PT;
* cabeamento de **par trançado (Copper Straight-Through)**;
* endereçamento IPv4 estático;
* testes de conectividade por meio do protocolo **ICMP (ping)**;
* análise detalhada de tráfego utilizando o modo **Simulation** e o envio de **Simple PDUs**.

## 3. Parte 1 — Rede com HUB e análise da propagação do sinal

### 3.1 Descrição do cenário

No primeiro experimento, foi montada uma rede local composta por:

* **3 PCs (PC0, PC1 e PC2)**;
* **1 hub**;
* cabos de par trançado conectando cada PC ao hub.

Todos os computadores foram configurados na mesma rede IP, conforme especificado.

<figure>
  <img src="img/part1/circuito.png" alt="Topologia da rede com hub">
  <figcaption>
    Figura 1 – Topologia da rede com hub (3 PCs conectados por par trançado).
  </figcaption>
</figure>

### 3.2 Configuração de endereçamento IP

Os endereços IP foram configurados manualmente (modo estático), conforme a tabela abaixo:

| Dispositivo | Endereço IP | Máscara   |
| ----------- | ----------- | --------- |
| PC0         | 10.0.0.5    | 255.0.0.0 |
| PC1         | 10.0.0.6    | 255.0.0.0 |
| PC2         | 10.0.0.7    | 255.0.0.0 |

<figure>
  <img src="img/part1/configuracao-ip.png" alt="Configuração de endereço IP em um dos computadores">
  <figcaption>
    Figura 2 – Configuração de endereço IP estático em um dos computadores do cenário com hub.
  </figcaption>
</figure>

### 3.3 Teste de conectividade

Após a configuração, foram realizados testes de conectividade utilizando o comando `ping` entre todos os computadores. Os testes retornaram respostas válidas, confirmando que a comunicação estava funcional.

<figure>
  <img src="img/part1/ping.png" alt="Resultado do teste de conectividade com ping no cenário com hub">
  <figcaption>
    Figura 3 – Resultado do teste de conectividade (ping) entre os computadores no cenário com hub.
  </figcaption>
</figure>

### 3.4 Envio de Simple PDU e observação da simulação

Com a rede operacional, foi enviado um **Simple PDU do PC0 para o PC1**, utilizando o modo **Simulation** do Packet Tracer. A simulação foi acompanhada passo a passo.

Observou-se que:

* a PDU enviada pelo PC0 chega ao hub;
* o hub replica o sinal elétrico para **todas as suas portas ativas**;
* consequentemente, **PC1 e PC2 recebem inicialmente o quadro**, mesmo que apenas o PC1 seja o destino final.

<figure>
  <img src="img/part1/simulacao.png" alt="Simulação da propagação da PDU em rede com hub">
  <figcaption>
    Figura 4 – Simulação da transmissão de uma Simple PDU em rede com hub, evidenciando a replicação do sinal para todos os nós.
  </figcaption>
</figure>

### 3.5 Análise conceitual — Parte 1

**a) Por que todos os nós recebem o quadro inicialmente dentro de um hub?**

Isso ocorre porque o **hub opera exclusivamente na camada física (camada 1 do modelo OSI)**. Ele não interpreta endereços MAC nem IP e atua apenas como um **repetidor multiporta**, replicando qualquer sinal elétrico recebido para todas as portas ativas.

**b) Relação com o conceito de meio compartilhado e desempenho na camada física**

Como todos os dispositivos conectados ao hub compartilham o mesmo meio físico, a transmissão de um único nó ocupa o canal para todos os demais. Esse comportamento caracteriza um **meio físico compartilhado**, no qual:

* todos os nós recebem o sinal, independentemente de serem destinatários;
* há maior risco de colisões (em cenários reais half-duplex);
* o desempenho é reduzido devido à contenção do meio e à necessidade de retransmissões.

## 4. Parte 2 — Rede com SWITCH e comparação física

### 4.1 Descrição do cenário

No segundo experimento, o hub foi substituído por um **switch Cisco 2960**, mantendo-se:

* os **mesmos PCs**;
* os **mesmos endereços IP**;
* a **mesma topologia física** (PCs conectados a um dispositivo central).

<figure>
  <img src="img/part2/circuito.png" alt="Topologia da rede com switch 2960">
  <figcaption>
    Figura 5 – Topologia da rede com switch Cisco 2960, mantendo os mesmos computadores e endereçamento IP.
  </figcaption>
</figure>

### 4.2 Estabilização das portas e conectividade

Após a conexão dos cabos, aguardou-se a estabilização das portas do switch. Em seguida, foram realizados testes de conectividade via `ping`, os quais confirmaram comunicação correta entre todos os PCs.

<figure>
  <img src="img/part2/ping.png" alt="Resultado do teste de conectividade com ping no cenário com switch">
  <figcaption>
    Figura 6 – Resultado do teste de conectividade (ping) entre os computadores no cenário com switch.
  </figcaption>
</figure>

### 4.3 Envio de Simple PDU e observação da simulação

Foi enviado novamente um **Simple PDU do PC0 para o PC1**, agora no cenário com switch, utilizando o modo **Simulation**.

Diferentemente do cenário com hub, observou-se que:

* a PDU entra no switch;
* o switch consulta/aprende a tabela de endereços MAC;
* a PDU é encaminhada **exclusivamente para a porta associada ao PC1**;
* os demais PCs não recebem o quadro.

<figure>
  <img src="img/part2/simulacao.png" alt="Simulação da transmissão da PDU em rede com switch">
  <figcaption>
    Figura 7 – Simulação da transmissão de uma Simple PDU em rede com switch, mostrando o encaminhamento seletivo para o host de destino.
  </figcaption>
</figure>

### 4.4 Comparação direta entre os cenários

<figure>
  <img src="img/part2/conclusao.png" alt="Comparação entre a propagação da PDU em hub e switch">
  <figcaption>
    Figura 9 – Comparação entre os cenários com hub e switch, evidenciando as diferenças entre meio físico compartilhado e comutação baseada em endereços MAC.
  </figcaption>
</figure>

### 4.5 Análise conceitual — Parte 2

**a) Comparação do fluxo do sinal elétrico no switch versus no hub**

No hub, o sinal elétrico é simplesmente replicado para todas as portas. Já no switch, o sinal recebido é interpretado na camada de enlace, encapsulado em quadros Ethernet e encaminhado de forma seletiva para a porta correta, com base nos endereços MAC.

**b) Por que a PDU não é propagada para todos os nós no switch?**

Porque o switch mantém uma **tabela de endereços MAC**, aprendida dinamicamente a partir dos quadros recebidos. Assim, quando o endereço de destino é conhecido, o switch realiza **encaminhamento unicast**, enviando a PDU apenas para a porta correspondente ao destinatário.

**c) O switch elimina o meio físico compartilhado?**

O switch elimina o **meio compartilhado no nível de colisão**, pois cada porta representa um segmento dedicado, normalmente operando em full-duplex. No entanto, o meio ainda é compartilhado no nível de **broadcast**, já que mensagens de broadcast continuam sendo propagadas dentro da mesma VLAN.

## 5. Conclusão

Os experimentos realizados demonstraram, de forma prática e visual, as diferenças fundamentais entre hubs e switches. Enquanto o hub opera como um dispositivo da camada física, caracterizando um meio compartilhado com baixo desempenho, o switch atua na camada de enlace, promovendo segmentação, encaminhamento seletivo e melhor eficiência na transmissão.

A comparação direta entre os dois cenários evidencia a importância da escolha adequada de dispositivos de interconexão para o desempenho e a escalabilidade das redes locais.

## Referências

- CISCO NETWORKING ACADEMY. **Cisco Packet Tracer**. Disponível em: [https://www.netacad.com](https://www.netacad.com). Acesso em: 26 fev. 2026.

- CISCO SYSTEMS. **Switching basics**. Disponível em: [https://www.cisco.com](https://www.cisco.com). Acesso em: 26 fev. 2026.

- CLOUDFLARE. **What is a network hub?** Disponível em: [https://www.cloudflare.com/learning/network-layer/what-is-a-network-hub/](https://www.cloudflare.com/learning/network-layer/what-is-a-network-hub/). Acesso em: 26 fev. 2026.

- CLOUDFLARE. **What is a network switch?** Disponível em: [https://www.cloudflare.com/learning/network-layer/what-is-a-network-switch/](https://www.cloudflare.com/learning/network-layer/what-is-a-network-switch/). Acesso em: 26 fev. 2026.

- GEEKSFORGEEKS. **Difference between hub and switch**. Disponível em: [https://www.geeksforgeeks.org/difference-between-hub-and-switch/](https://www.geeksforgeeks.org/difference-between-hub-and-switch/). Acesso em: 26 fev. 2026.

- STUDYTONIGHT. **Hub vs switch**. Disponível em: [https://www.studytonight.com/computer-networks/hub-and-switch](https://www.studytonight.com/computer-networks/hub-and-switch). Acesso em: 26 fev. 2026.

- TECHTARGET. **Collision domain**. Disponível em: [https://www.techtarget.com/searchnetworking/definition/collision-domain](https://www.techtarget.com/searchnetworking/definition/collision-domain). Acesso em: 26 fev. 2026.

