Antes de seguir as instruções deste tutorial, é necessário instalar os seguintes softwares:

a) Erlang, versão OTP 18 ou superior, disponível em https://www.erlang-solutions.com.

b) Git, disponível em https://git-scm.com/downloads.

Obs.: Esta fora do escopo desta wiki explicar como instalar o Erlang ou o Git, pois basicamente, o processo de instalação se traduz em baixar o software e executar o instalador.

***

## Clonar o projeto github localmente

<b>Linux:</b>
```
$ git clone https://github.com/erlangMS/msbus.git
Cloning into 'msbus'...
remote: Counting objects: 1603, done.
remote: Total 1603 (delta 0), reused 0 (delta 0), pack-reused 1603
Receiving objects: 100% (1603/1603), 761.23 KiB | 285.00 KiB/s, done.
Resolving deltas: 100% (1063/1063), done.
Checking connectivity... done.
agilar@puebla:~/ErlangMS$ 
```

<b>Windows:</b><br>
```
c:> git clone https://github.com/erlangMS/msbus.git
Cloning into 'msbus'...
remote: Counting objects: 1603, done.
remote: Total 1603 (delta 0), reused 0 (delta 0), pack-reused 1603
Receiving objects: 100% (1603/1603), 761.23 KiB | 285.00 KiB/s, done.
Resolving deltas: 100% (1063/1063), done.
Checking connectivity... done.
```

Obs.: Incluir o caminho/path do software git na variável de ambiente 'PATH' do Windows através do Painel de Controle.

## Instalar a ferramenta rebar (build and packaging tool for Erlang applications)

Passo 1: Baixar o projeto rebar no git em https://github.com/basho/rebar.git

Passo 2: Executar o script bootstrap.sh.

Em ambiente Linux também pode ser utilizado apt-get e instalar o pacote rebar. 
```
$ sudo apt-get install rebar
```

Obs 1.: É muito importante que esta ferramenta seja instalada pois fazer as compilações e gerenciar as dependências manualmente pode ser propenso a erros.

Obs 2.: Incluir o caminho/path da pasta "bin" da pasta de instalação do rebar na variável de ambiente 'PATH' do Windows através do Painel de Controle.


## Compilando o código fonte com rebar

```
$ cd msbus
$ rebar get-deps
$ rebar compile
```

## Configurando o barramento

O barramento possui um arquivo de configuração chamado *msbus.conf* localizado na pasta *priv/conf*. Edite este arquivo com o conteúdo a seguir:

```JSON
{
	"tcp_listen_address" : ["127.0.0.1"],
	"tcp_port": 2301,
	"tcp_keepalive": "true",
	"tcp_nodelay": "true",
	"tcp_max_http_worker" : 12,
	"log_file_dest" : "logs",
	"log_file_checkpoint" : 6000
}
```

###Sobre os parâmetros

tcp_listen_address - Define a lista de IPs que o barramento vai utilizar. Por default 127.0.0.1.

tcp_listen_address - Define a porta que o barramento vai escutar as requisições HTTP/REST. O default é 2301.

tcp_keepalive - habilita a configuração keepalive do TCP/IP. O default é true.

tcp_nodelay - habilita a configuração tcp_nodelay do TCP/IP. O default é true.

tcp_max_http_worker - Define quantos processos serão instanciados para processar a fila de requisições HTTP/REST.

log_file_dest - Define o caminho da pasta de logs. Por default é logs.

log_file_checkpoint - Define quanto tempo em microsegundos o barramento vai armazenar os logs em cache para evitar chamadas ao sistema de arquivo. O default é 6ms. 

###Outros parâmetros opcionais

cat_host_alias - Define uma lista de aliases para os nomes ou IPs dos servidores onde estão executando os servidores de aplicação que contém os serviços ErlangMS publicados.


## Executando o barramento

```
Linux:
$ ./start.sh

Windows:
start.bat
```

