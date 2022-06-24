Vamos aprender a baixar as mensagens de voz padrão do Asterisk em portugês.

Acesse o site https://www.asterisksounds.org/pt-br/download. Você verá lá o link para os áudios em português. Para baixar e instalar siga os passos abaixo.

Passo 1 - Instale o unzip

apt-get install unzip

Passo 2 - Vá para o diretório abaixo e descompacte os arquivos

mkdir /var/lib/asterisk/sounds/pt_BR <br/>
cd /var/lib/asterisk/sounds/pt_BR <br/>
wget -O core.zip https://www.asterisksounds.org/pt-br/download/asterisk-sounds-core-pt-BR-sln16.zip <br/>
wget -O extra.zip https://www.asterisksounds.org/pt-br/download/asterisk-sounds-extra-pt-BR-sln16.zip<br/>
unzip core.zip<br/>
unzip extra.zip<br/>

Passo 3 - Pequenos ajustes para o correio de voz

cd /var/lib/asterisk/sounds/pt_BR<br/>
cp hours.sln16 digits<br/>
cd digits<br/>
cp thousand.sln16 1000.sln16<br/>