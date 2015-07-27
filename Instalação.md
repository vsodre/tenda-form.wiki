Para instalar o Tenda Form, e ter acesso a todas as suas funcionalidades, é necessário um sistema linux. Neste tutorial vamos assumir que você esteja usando o Ubuntu.

## Configuração do Sistema

O Tenda Form depende que seu sistema tenha instalado os seguintes pacotes:
* PHP >= 5.5.9 com as extensões: OpenSSL, PDO, Mbstring, Tokenizer
* Apache 2
* MongoDB

No Ubuntu essas dependências são sanadas com o seguinte comando

    sudo apt-get install php5 apache2 mongodb libapache2-mod-php5 php5-mongo git

### Baixando o Composer

Antes de baixar o Tenda Form, precisamos do [Composer](https://getcomposer.org) para que possamos instalar seus pacotes. Você pode ter todas as informações sobre instalação na página de [Download](https://getcomposer.org/download). Mas vamos agilizar logo este tutorial com o seguinte comando:

    curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin -- --filename=composer

## Instalando o tenda Form

Após sucesso no passo anterior, vamos instalar nosso programa. No terminal, baixe o código do Tenda Form com o seguinte comando:

    git clone https://github.com/vsodre/tenda-form

Concluído o download, use o [Composer](https://getcomposer.org) para instalar os módulos do Tenda Form:

    composer install -d tenda-form/

Por fim, use o instalador do programa para configura-lo:

    cd tenda-form; sudo php artisan install

