<p align="justify">O <a href="https://github.com/PJ-Singh-001/Cubic">Cubic</a> é um programa para distros Ubuntu, podendo ser utilizado até mesmo no Linux Mint e Zorin OS, para criar customizações dessa mesma distro. Utilizaremos uma ISO do site oficial do Ubuntu, mais especificamente a versão 22.04 LTS, isto é, a última versão de suporte de longo prazo. </p>

![Cubic](https://github.com/italovin/linuxzero-so/blob/main/images/cubic_512x512.png)

<p align="justify">As personalizações são feitas desde aspectos mais simples, como nome, versão e etc., até adição de arquivos, pré-instalação de programas na ISO, personalização do instalador Ubiquity e modificação das telas de inicialização e de login. Essas últimas são todas feitas utilizando o terminal virtual dentro do Cubic, que é o Terminal Page, utilizando uma série de comandos e adição de arquivos.</p>

## Instalação do Cubic

Entre em um terminal em qualquer distro de base Ubuntu e cole ou execute os executes comandos:<br>
<pre><code>sudo apt-add-repository universe
sudo apt-add-repository ppa:cubic-wizard/release
sudo apt update
sudo apt install --no-install-recommends cubic</code></pre>

Após isso, o Cubic pode ser encontrado no menu de aplicativos do Gnome.

## Páginas do Cubic

Podemos configurar diversas opções no Cubic. A tela inicial é esta:<br>
![Captura de tela de 2023-12-02 17-06-46](https://github.com/italovin/linuxzero-so/assets/141502370/f8a067fe-7621-47a4-bc07-7bb890c32fdc)

Ao inserirmos um caminho onde colocaremos nosso projeto de ISO customizada, avançaremos para isto:<br>
![Captura de tela de 2023-12-02 17-07-35](https://github.com/italovin/linuxzero-so/assets/141502370/ded7524a-c14a-47b8-9d2f-6e123ee9fb7b)

Inserimos as informações de nome da distro, nome da ISO, versão e etc. para finalmente chegarmos numa das páginas principais, que é a Terminal Page:<br>
![Captura de tela de 2023-12-02 17-07-49](https://github.com/italovin/linuxzero-so/assets/141502370/05a00847-2acd-4b90-a79c-a0d8de0f6ff7)

Nessa página, que é um terminal virtual, realizaremos diversas configurações, adição de arquivos e parâmetros para a personalização da distro Zero.