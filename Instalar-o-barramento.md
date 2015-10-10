Antes de seguir as instruções deste tutorial, é necessário instalar os seguintes softwares:

a) Erlang, versão OTP 18 ou superior, disponível em https://www.erlang-solutions.com.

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
$ cd ppca_soa
$ rebar get-deps
$ rebar compile
```

## Executando a aplicação ppca_soa

**erl**

```
$ cd ppca_soa
$ cd ebin
$ erl
1> l(ppca_soa).
2> WebServer = ppca_soa:start(2301).
```

Obs.: Usar manualmente o erl é propenso a erros pois o caminho das libs não estará configurado.

**Pela linha de comando (RECOMENDADO)**

```
Linux:
$ cd ppca_soa
$ ./start_server.sh

Windows:
cd ppca_soa
start_server.bat
```

## Iniciar os estudos com Erlang

Uma ótima fonte de estudo é este link: https://github.com/0xAX/erlang-bookmarks/blob/master/ErlangBookmarks.md