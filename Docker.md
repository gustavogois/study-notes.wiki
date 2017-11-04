# Instalação

## Requisitos:
- Versão 64 bits
- Windows 10, Pro, ... Home Edition não funciona. 
- Necessita ter a virtualização habilitada (para conferir: Painel de Controle > Desempenho).

# Comandos

- ```docker version``` - exibe a versão do docker.
- ```docker ps``` - exibe os containers em execução
    - ```docker ps -a``` - exibe todos os containers, em execução ou não
    - ```docker ps -q`` - para todos os containers de uma vez
- ```docker images``` - lista as imagens já existentes
- ```docker run```
    - ```docker run NOME_DA_IMAGEM``` - cria um container com a respectiva imagem passada como parâmetro.
    - ```docker run -d NOME_DA_IMAGEM``` - executamos-o sem atrelar o nosso terminal ao terminal do container
    - ```docker run -it NOME_DA_IMAGEM``` - conecta o terminal que estamos utilizando com o do container.
    - ```docker run -d -P --name NOME dockersamples/static-site``` - ao executar, dá um nome ao container.
    - ```docker run -d -p 12345:80 dockersamples/static-site``` - define uma porta específica para ser atribuída à porta 80 do container, neste caso 12345. (se não definir uma porta específica, o Docker atribuirá uma porta qualquer)
    - ```docker run -d -P -e AUTHOR="Douglas Q" dockersamples/static-site``` - atribuir valor a uma variável de ambiente
- ```docker port id``` - Verifica o mapeamento de portas internas e externas
- ```docker start ID_CONTAINER``` - inicia o container com id em questão.
    - ```docker start -a -i ID_CONTAINER``` - inicia o container com id em questão e integra os terminais, além de permitir interação entre ambos.
- ```docker stop ID_CONTAINER``` - interrompe o container com id em questão.
    - ```docker stop -t 0 $(docker ps -q)``` - permite definir o tempo que deseja-se aguardar, nesse caso zero.
- ```docker rm ID_CONTAINER``` - remove o container com id em questão.
    - ```docker container prune``` - remove todos os containers que estão parados.
    - ```docker rm -f ID``` - pára e remove
    - ```docker rmi NOME_DA_IMAGEM``` - remove a imagem passada como parâmetro.
- ```docker run -v "CAMINHO_VOLUME" NOME_DA_IMAGEM``` - cria um volume no respectivo caminho do container.
    - ```docker run -it -v "C:\tmp:/var/www" ubuntu```
        - obs.: Os dados ficam salvos no Docker Host
    - ```docker run -p 8080:3000 -v "c:/tmp/volume-exemplo:/var/www" -w "/var/www" node npm start```
        - Mapeia a porta interna da aplicação (3000) para a porta 8080 do seu computador
        - Mapeia o volume de c/tmp/volume-exemplo para /var/www
        - working directory: -w indica o diretório onde os comandos node npm start devem ser executados
- ```docker inspect ID_CONTAINER``` - retorna diversas informações sobre o container.
- ```exit``` - sai do container

## Interpolação de comandos
- ```docker stop $(docker ps -q)```

## Criar imagens
- Criar arquivo dockerfile
```
FROM node:latest
MAINTAINER Gustavo Gois
ENV NODE_ENV=production
ENV PORT=3000
COPY . /var/www
WORKDIR /var/www
RUN npm install
ENTRYPOINT npm start
EXPOSE $PORT
```
    - FROM: a partir de qual imagem está criando a imagem atual
    - MAINTAINER: mantenedor da imagem que está sendo criada
    - ENV: seta variáveis de ambiente
    - COPY: copia os arquivos desse diretório (.) para /var/www
    - WORKDIR: diretório de trabalho
    - RUN: comandos a serem executados, nesse caso, de instalação de pacotes do node. Lembrando que como setamos o WORKDIR, os pacotes serão instalados nesse diretório.
    - ENTRYPOINT: comando inicial que deve ser executado quando a imagem estiver pronta.
    - EXPOSE: porta da aplicação que rodará na imagem
- ```docker build -f dockerfile -t gustavogois/node .```
    - ```docker run -d -p 8080:3000 gustavogois/node```
- ```docker push gustavogois/node```
    - Obs.: É preciso ter feito login
- ```docker pull <nome_da_imagem>``` - atualiza a imagem no computador local a partir do docker hub
- Lembrar que:
    - as imagens são read-only sempre
    - um container é uma instância de uma imagem

# Comunicação entre containers

- É muito comum utilizarmos vários containers para uma mesma aplicação: load balance, app, database, etc.
- Por default, todos os containers rodam na mesma rede
    - ```hostname -i``` - exibe o ip do container, uma vez executado no terminal ligado a um container
    - ```apt-get update && apt-get install -y iputils-ping``` - instala o comando ping, uma vez que a imagem ubuntu possuí apenas o básico
    - É possível fazer pings entre os containers que estão na rede default do Docker, através do IP de cada um. Mas o Docker não permite que possamos utilizar os nomes dos containers para estabelecer a comunicação entre eles.

## Criando as próprias redes

- Em sua própria rede é possível comunicar com os containers utilizando os nomes
- ```docker network create --driver bridge minha-rede```
    - ```docker network ls``` - lista as redes
- ```docker run -it --name meu-container-ubuntu --network minha-rede ubuntu```

# Exemplo de uma aplicação web com acesso ao BD

1) Baixar as imagens:
```
docker pull douglasq/alura-books:cap05
docker pull mongo
```
Na imagem douglasq/alura-books, não há muito mistério. Ela possui o arquivo server.js, que carrega algumas dependências e módulos que são instalados no momento em que rodamos a imagem. Esse arquivo carrega também as configurações do banco, que diz onde o banco de dados estará hosteado, no caso o seu host será meu-mongo, e o database, com nome de alura-books. Então, quando formos rodar o container de MongoDB, seu nome deverá ser meu-mongo. Além disso, o arquivo realiza a conexão com o banco, configura a porta que será utilizada (3000) e levanta o servidor .
    
No Dockerfile da imagem, também não há mistério, é basicamente o que vimos no vídeo anterior. Por fim, temos as rotas, que são duas: a rota /, que carrega os livros e os exibe na página, e a rota /seed, que salva os livros no banco de dados.
    
2) Executar o container do BD:

```docker run -d --name meu-mongo --network minha-rede mongo```

3) Executar o container da aplicação

```docker run --network minha-rede -d -p 8080:3000 douglasq/alura-books:cap05```
    
Agora, acessamos a página http://localhost:8080/seed/ para salvar os livros no banco de dados. Após isso, acessamos a página http://localhost:8080/ e vemos os dados livros são extraídos do banco e são exibidos na página. 

# Docker Compose

- Utiliza um arquivo de texto com a extensão .yml ou .yaml
- A aplicação que iremos utilizar como exemplo possuí um Nginx como load balancer, conversando com algumas instâncias de meu servidor e uma instância de BD.
    - server.js - servidor Node, que se conecta ao MongoDB
    - alura-books.dockerfile - cria a imagem da aplicação
    - nginx.dockerfile - imagem customizada do nginx
```
FROM nginx:latest
MAINTAINER Douglas Quintanilha
COPY /public /var/www/public
COPY /docker/config/nginx.conf /etc/nginx/nginx.conf
RUN chmod 755 -R /var/www/public
EXPOSE 80 443
ENTRYPOINT ["nginx"]
# Parametros extras para o entrypoint
CMD ["-g", "daemon off;"]
```
        - Na pasta public estão os css e as páginas estáticas.Copia justamente para o nginx porque o nginx será o responsável para distribuir essas páginas.