
# UNIVERSIDADE COMUNITÀRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ ESCOLA POLITÉCNICA
# ESCOLA POLITÉCNICA
# Título: "_Sistema de gerenciamento de sorteios - SORT.IO_" 

## Equipe - Desenvolvedor:
**Rafael Rodegheri Colaço**

## Chapecó - SC | 2023-2

# Introdução
## 1.1 Resumo do Projeto (Descrição textual)
**Visão geral**: O sistema de gestão de sorteios é uma plataforma web que facilita a organização e realização de sorteios. Ele pode ser usado em eventos públicos, privados ou internos de uma empresa. O sistema é acessado através da leitura de um QR Code ou de um link, levando o usuário a uma tela de cadastro.

**Clientes**: Os usuários do sistema são tanto os participantes dos sorteios quanto os funcionários da empresa que promove o sorteio. Os participantes se cadastram fornecendo informações como nome, email, telefone, estado e cidade, e indicam seu relacionamento com a empresa e o objetivo do seu envolvimento com o sorteio. Os funcionários da empresa têm acesso a um portal de administração onde podem gerenciar os sorteios e os participantes.

**Objetivos**: O principal objetivo do sistema é facilitar a gestão de sorteios. Ele permite o cadastro de novos sorteios com informações como data, prazo para inscrição, itens sorteados e número de ganhadores. O sistema encerra automaticamente o sorteio na data e hora programadas ou quando o administrador decide finalizá-lo. Após o encerramento do sorteio, os vencedores são notificados por email ou SMS com detalhes sobre o prêmio que ganharam.

## 1.2 Plataforma de Desenvolvimento
Será utilizado a combinação perfeita para web, Typescript com Node.js.

**Hardware necessário:** Computador equipado com um sistema operacional com interface gráfica(Windows, MacOS, Ubuntu) com 16 a 64 gigas de memória ram, um processador com GHz superior a 2.4GHz.

**Typescript:**
>  IDE: Visual Studio Code. Frameworks: React, Next, ambos para desenvolvimento web. Gerenciador de pacotes: Yarn. Banco de Dados: Postgresql versão < 14.

**Node.js**
> IDE: Visual Studio Code. Frameworks: Express.js. Gerenciador de pacotes: Yarn. Banco de dados: Postgresql versão < 14. 

## 1.3 Plataforma de operação
A plataforma de operação é o ambiente no qual o sistema ou aplicativo será executado. O sistema de gerenciamento de sorteios se beneficiará das seguintes características:

**Operação em computadores:**
> Hardware: Processador Intel Core 2 Quad ou superior, 4 GB de RAM. Sistema operacional: Windows, MacOS, Ubuntu. Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge, Opera.

**Operação em celulares:**
> Hardware: Processador Snapdragon 668 ou superior, 3 GB de RAM. Sistema operacional: Android, IOS. Navegador Web: Google Chrome, Safari.

**Operação em servidores:**
> Hardware: Servidor AWS. Sistema operacional: Ubuntu Server. Servidor Web: Nginx. Banco de dados: Postgresql. Linguagens de programação: Typescript, Node.JS. Frameworks: React, Next, Express.js. o Servidor deverá ser capaz de suportar multiplas requisições de usuários.

## 1.4 Definições de siglas


## 1.5 Perspectiva do produto
### 1.5.1 Modos de operação
**Modo de operação baseado em web:** o sistema é acessado por meio de um navegador web em um dispositivo conectado à internet, onde o usuario pode acessar o site e efetuar cadastros de sorteios, criação de qr code, realização de sorteio e se cadastrar para um sorteio.

### 1.5.2 Requisitos de adaptação ao ambiente
O usuário deve conter um dispositivo que possua internet, deve conter o conhecimento minimo de informatica para conseguir se adaptar ao layout do sistema. Deve cadastrar os sorteios com número de participantes, número de vencedores, data do sorteio.

## 1.6 Funções do produto
**R.1 - Realizar sorteios**

**R.2 - Adquirir novos clientes e/ou colaboradores**

**R.3 - Administrar os itens do sorteio**

**R.4 - Administrar e validar os ganhadores dos sorteios**

## 1.7 Características dos usuários
**Clientes**
* Os clientes de um aplicativo de sorteio são indivíduos que buscam a emoção e a possibilidade de ganhar prêmios através da participação em sorteios. Eles são caracterizados por sua curiosidade, esperança e entusiasmo. Esses usuários podem variar desde aqueles que participam ativamente e regularmente, até aqueles que participam ocasionalmente ou estão apenas começando a explorar o aplicativo. Independentemente da frequência de uso, todos compartilham o interesse comum em ganhar prêmios e a satisfação que vem com a participação em sorteios. Eles valorizam a facilidade de uso, a variedade de prêmios disponíveis e a transparência e justiça do processo de sorteio.

**Administradores**
* Os administradores de um aplicativo de sorteio, sejam eles indivíduos ou equipes, assumem a responsabilidade primordial pela gestão e operação do referido aplicativo. Eles se distinguem por sua meticulosidade, integridade e dedicação à transparência e justiça. Os administradores são responsáveis pela organização do sorteio, seleção de prêmios, comunicação com os usuários, manutenção de sorteios e a ánalise dos dados

## 1.8 Restrições
**Em construção**

## 1.9 Hipóteses de trabalho
**Em construção**

# 2 Requisitos específicos

## 2.1 Interfaces externas

### 2.1.1 Visão geral
O sistema de gestão de sorteios é um sistema web voltado para a gestão e realização de sorteios, onde o mesmo pode ser utilizado em eventos públicos, fechados e internos em sua empresa.
	O sistema deve iniciar a partir da leitura de um QR Code ou a abertura do link, onde o usuário é direcionado para uma tela de cadastro, onde pode inserir o seu nome, email, telefone, estado e cidade.
	Na próxima tela, ele pode selecionar se já faz parte do grupo de clientes da empresa. Prosseguindo para a próxima tela, ele seleciona qual é o intuito que ele possui com a instituição que está promovendo o sorteio, sendo a aquisição do produto, conhecer a empresa ou trabalhar com a empresa.
	Esta é a tela que o usuário que está concorrendo ao sorteio poderá verificar, já para a empresa que está promovendo, seus funcionários poderão ter acesso ao portal de administração de sorteios.
	Neste portal, o usuário “master” poderá cadastrar outros usuários para utilizarem o sistema, poderá verificar as pessoas que se inscreveram para os sorteios da empresa, também existindo a possibilidade de alterar os dados destas pessoas, e o principal módulo seria o de cadastro de sorteios, podendo cadastrar a data do sorteio, a data limite de inscrição para o sorteio, os itens do sorteio e a quantidade de pessoas que podem ganhar esse sorteio.
	Neste sistema de sorteios, ele deverá encerrar automaticamente ao chegar na data e hora do sorteio ou, caso o usuário do portal queira, pode finalizar no momento que ele achar conveniente, não conseguindo mais abrir o mesmo sorteio nem alterar os ganhadores.
	Caso você seja um ganhador, ele deve enviar automaticamente um email e/ou um sms para seu número informando qual sorteio você ganhou, qual foi os números sorteados e qual é o seu prêmio.

### 2.1.2
**Em construção**

## 2.2 Requesitos funcionais

### 2.2.1 Diagramas de casos de uso
Em Construção

### 2.2.2 Fluxos dos casos de uso

**Acessar o site de cadastro**
* O cliente acessa o site para se cadastrar no sorteio.

**Enviar seus dados para a empresa**
* O cliente envia seus dados pessoais para a empresa através do site.

**Armazenar os dados de cadastro**
*A empresa recebe e armazena os dados enviados pelo cliente em seu sistema.

**Cadastrar cliente no sistema**
* A empresa registra o cliente no sistema para participação no sorteio.

**Validar dados**
* A empresa valida os dados enviados pelo cliente para garantir que estão corretos e completos.

**Cadastrar quantidade de vencedores**
* A empresa registra a quantidade de vencedores que serão selecionados no sorteio.

**Verificar dados dos clientes ganhadores**
* Após o sorteio, a empresa verifica os dados dos clientes que foram selecionados como vencedores.

**Realizar sorteio**
*  Finalmente, a empresa realiza o sorteio e anuncia os vencedores.