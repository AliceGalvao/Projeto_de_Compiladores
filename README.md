## Projeto_de_Compiladores

Equipe: Alice Galvão Vasconcelos e Juliana Danzi d'Amorim Ferreira

# Motivação 

Linguagem para descrever uma rede em poucas linhas e gerar os comandos Cisco IOS dos roteadores: VLSM, Router-on-a-Stick, RIPv2 e DHCP Relay.

Idealizamos nosso projeto a partir da necessidade de reescrita repetitiva de uma sequência de comandos na configuração de um projeto da disciplina de Redes de Computadores Nesse projetos configuramos Switchs, roteadores e um servidor, e continuamente tinhamos que configurar manualmente esses dispositivos com os mesmos comandos.

Para facilitar esse processo, criamos essa linguagem de domínio específico (DSL). A rede é vai ser descrita em linhas contendo: o bloco de endereços disponível, os roteadores com suas VLANs e quantos hosts cada uma precisa, os enlaces entre os roteadores e onde fica o servidor DHCP. A partir dessa descrição, o compilador faz automaticamente as tarefas que antes eram feitas à mão:

Cálculo do VLSM: escolhe a menor máscara que comporta cada sub-rede e distribui os endereços dentro do bloco, sem sobreposição e sem desperdício;
Router-on-a-Stick: cria uma subinterface por VLAN, com encapsulamento dot1Q e o endereço do gateway;
DHCP Relay: adiciona o ip helper-address apontando para o servidor em cada subinterface;
RIPv2: gera o bloco router rip de cada roteador com as redes certas e as LANs como passive-interface.
A linguagem previne a ocorrência de erros que comumente ocorrem configurando manualmente: máscaras calculadas erradas, sub-redes/interfaces/VLANs repetidas. Esses problemas são detectados pela análise semântica. Descrevemos a rede em X linhas e geramos toda a configuração dos roteadores, pronta para colar no terminal do Cisco Packet Tracer.

descrição informal da linguagem
guia de como executar o compilador
exemplos de programas.
