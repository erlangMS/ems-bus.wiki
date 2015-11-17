Antes de seguir as instruções deste tutorial, é necessário instalar os seguintes softwares:

a) Erlang, versão OTP 18 ou superior, disponível em https://www.erlang-solutions.com.

Passo 1: Baixar o pacote do software Erlang

Passo 2: Instalar o pacote com dpkg

<b>Exemplo em Linux:</b>
```
$ sudo dpkg -i esl-erlang_18.1-1-ubuntu-vivid_amd64.deb
```

b) Git, disponível em https://git-scm.com/downloads.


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

O barramento possui um arquivo de configuração chamado msbus.conf localizado na pasta "priv/conf". Edite este arquivo com o conteúdo a seguir:

```JSON
{
	"tcp_listen_address" : ["127.0.0.1"],
	"tcp_port": 2301,
	"tcp_keepalive": "true",
	"tcp_nodelay": "true",
	"tcp_max_http_worker" : 10,
	"log_file_dest" : "logs",
	"log_file_checkpoint" : 6000
}
```

###Sobre os parâmetros

tcp_listen_address - Permite definir a lista de IPs que o barramento vai utilizar.

tcp_listen_address - Permite definir a porta que o barramento vai escutar as requisições de serviços.


###Outros parâmetros opcionais

cat_host_alias - Permite definir um alias para o nome dos servidores onde estão executando os servidores de aplicação que contém os serviços.


## Executando o barramento

```
Linux:
$ ./start.sh

Windows:
start.bat
```

