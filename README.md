# Projeto_de_Compiladores

Equipe: Alice Galvão Vasconcelos e Juliana Danzi d'Amorim Ferreira

## Motivação

Linguagem para descrever uma rede em poucas linhas e gerar os comandos Cisco IOS dos roteadores: VLSM, Router-on-a-Stick, RIPv2 e DHCP Relay.

Idealizamos nosso projeto a partir da necessidade de reescrita repetitiva de uma sequência de comandos na configuração de um projeto da disciplina de Redes de Computadores 2. Nesse projeto configuramos switches, roteadores e um servidor, e continuamente tínhamos que configurar manualmente esses dispositivos com os mesmos comandos.

Para facilitar esse processo, criamos essa linguagem de domínio específico (DSL). A rede vai ser descrita em linhas contendo: o bloco de endereços disponível, os roteadores com suas VLANs e quantos hosts cada uma precisa, os enlaces entre os roteadores e onde fica o servidor DHCP. A partir dessa descrição, o compilador faz automaticamente as tarefas que antes eram feitas à mão:

- Cálculo do VLSM: escolhe a menor máscara que comporta cada sub-rede e distribui os endereços dentro do bloco, sem sobreposição e sem desperdício;
- Router-on-a-Stick: cria uma subinterface por VLAN, com encapsulamento dot1Q e o endereço do gateway;
- DHCP Relay: adiciona o ip helper-address apontando para o servidor em cada subinterface;
- RIPv2: gera o bloco router rip de cada roteador com as redes certas e as LANs como passive-interface.

A linguagem previne a ocorrência de erros que comumente ocorrem configurando manualmente: máscaras calculadas erradas, sub-redes/interfaces/VLANs repetidas. Esses problemas são detectados pela análise semântica. Descrevemos a rede em 15 linhas e geramos toda a configuração dos roteadores, pronta para colar no terminal do Cisco Packet Tracer.

## Descrição informal da linguagem

Partes do Compilador: gramática, análise léxica e sintática, análise semântica, cálculo do VLSM, geração de código e otimização

*Gramática*

- bloco REDE: bloco de endereços de onde saem todas as sub-redes.
- servidor NOME em ROTEADOR INTERFACE: servidor DHCP ligado a um roteador.
- roteador NOME INTERFACE { vlan ... }: roteador com Router-on-a-Stick, uma subinterface por VLAN.
- vlan NOME ID hosts N: VLAN e quantos hosts ela precisa.
- link R1 INTERFACE - R2 INTERFACE: enlace ponto a ponto entre dois roteadores.

```
vlan : "vlan" NOME NUM "hosts" NUM

?com : "bloco" REDE -> bloco
     | "servidor" NOME "em" NOME INTERFACE -> servidor
     | "roteador" NOME INTERFACE "{" vlan+ "}" -> roteador
     | "link" NOME INTERFACE "-" NOME INTERFACE -> link

prog : com+

REDE: /[0-9]+(\.[0-9]+){3}\/[0-9]+/
NOME: /[A-Za-z_][A-Za-z0-9_]*/
INTERFACE: /[A-Za-z]+[0-9]+(\/[0-9]+)+/
NUM: /[0-9]+/
SPACE: /[ \t\n\r]+/
%ignore SPACE
```

*Análise léxica e sintática*

O Lark lê o programa com a gramática acima e gera a árvore sintática. Erros de sintaxe são informados com linha e coluna.

*Análise semântica*

Nela percorremos a árvore e verificamos:
- se existe exatamente um bloco;
- se algum roteador foi declarado mais de uma vez;
- se alguma interface foi usada duas vezes no mesmo roteador;
- se há VLAN com ID repetido ou com nome repetido no mesmo roteador;
- se a VLAN 1 foi usada (não pode ser usada pois é a nativa);
- se o bloco comporta todas as sub-redes.

*Cálculo do VLSM*

Para cada VLAN, servidor e enlace, calcula a menor máscara que comporta os hosts e aloca os endereços no bloco.

*Geração de código*

Percorre a árvore e gera os comandos Cisco IOS de cada roteador: interfaces, subinterfaces dot1Q, ip helper-address e RIPv2.

*Otimização*

- Ordem de alocação do VLSM: alocar as sub-redes na ordem em que foram escritas cria buracos no bloco. O otimizador reordena da maior para a menor e informa quantos endereços foram economizados.
- Eliminação de código morto: se um roteador não tem nenhuma interface ativa no RIP (todas são LANs passivas), ele não tem vizinhos, e o bloco router rip é removido.

A saída do compilador vai conter:

- a tabela VLSM (sub-rede e máscara de cada VLAN, servidor e enlace);
- os comandos de cada roteador, de enable até write memory;
- os dados dos pools DHCP (gateway, primeiro endereço e máscara de cada VLAN), para configurar o servidor.

## Guia de como executar o compilador

Abra no Google Colab o projeto e clique em 'executar tudo', todas as etapas do compilador vão rodar e também os exemplos já prontos. Caso queira utilizar o compilador chame a função compilar e preencha o parâmetro dela com as informações da rede respeitando a gramática descrita.

## Exemplos de programas

[Exemplo 1] rede do projeto de Redes 2: exemplo padrão

```
bloco 192.168.8.0/21

servidor DHCP em R1 Gig0/0

roteador R4 Gig0/0 {
    vlan Visitantes  10 hosts 200
    vlan Operacional 20 hosts 100
}

roteador R5 Gig0/0 {
    vlan Diretoria 10 hosts 25
    vlan TI        20 hosts 50
}

link R1 Se0/0/1 - R3 Se0/0/0
link R1 Se0/0/0 - R2 Se0/0/0
link R1 Se0/1/0 - R4 Se0/0/0
link R1 Se0/1/1 - R5 Se0/0/0
link R2 Se0/0/1 - R3 Se0/0/1
```

[Exemplo 2] escritório com um único roteador: para testar a remoção do RIP já que não há enlaces com outros roteadores

```
bloco 10.10.0.0/22

servidor SRV em Matriz Gig0/1

roteador Matriz Gig0/0 {
    vlan Vendas     10 hosts 120
    vlan Convidados 99 hosts 60
    vlan RH         20 hosts 30
}
```

[Exemplo 3] erros detectados pelo compilador: semântico (1) e sintático (2)

(1)

```
bloco 192.168.8.0/21
roteador R4 Gig0/0 {
    vlan Visitantes  1  hosts 200
    vlan Operacional 20 hosts 100
    vlan Diretoria   20 hosts 25
}
link R1 Se0/0/1 - R4 Se0/0/0
link R1 Se0/0/0 - R2 Se0/0/0
```

(2)

```
bloco 192.168.8.0/21
roteador R4 { vlan Visitantes 10 hosts 200 }
```
