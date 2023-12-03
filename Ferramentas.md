## Ferramentas pré-instaladas

<p align="justify">Foram instaladas diversos pacotes e programas que servirão de ambiente de desenvolvimento para as mais diversas aplicações e linguagens, como o editor de texto e IDE VS Code, o compilador da linguagem C GNU-GCC, gerenciador de pacotes Python-Pip, o versionador de código Git, o kit de desenvolvimento Java OpenJDK e o kit de desenvolvimento .NET da Microsoft</p>

## Instalação via terminal

Primeiramente, após entrarmos na Terminal Page, iremos instalar diversos programas que estão disponíveis nos repositórios oficiais do Ubuntu. Assim, executamos:
<pre><code>apt update
apt upgrade
apt install gcc python3-pip git openjdk-19-jdk</code></pre>
É importante notarmos que não é precisamos de "sudo" antes desses comandos, já que o terminal virtual entra automaticamente em ambiente root ou de superusuário.

Agora instalaremos outros pacotes que estão em outros repositórios, como os da Microsoft. Assim, para instalarmos o Visual Studio Code:
<pre>apt-get install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg
apt install apt-transport-https
apt update
apt install code</code></pre>

E agora, instalando a SDK do .NET, que também fica no repositório da Microsoft:
<pre><code>wget https://packages.microsoft.com/config/ubuntu/$repo_version/packages-microsoft-prod.deb -O packages-microsoft-prod.deb

# Install Microsoft signing key and repository
sudo dpkg -i packages-microsoft-prod.deb

# Clean up
rm packages-microsoft-prod.deb

# Update packages
sudo apt update

sudo apt install dotnet-sdk-7.0</code></pre>

Com isso, instalamos os seguintes programas:<br>
### GNU Compiler Collection

O GNU Compiler Collection (chamado usualmente por GCC) é um conjunto de compiladores de linguagens de programação produzido pelo projecto GNU para construir um sistema operativo semelhante ao Unix livre. Faz parte do sistema operativo GNU e FSF, sendo uma das ferramentas essenciais para manter o software livre, pois permite compilar o código-fonte em binários executáveis para as várias plataformas informáticas mais comuns. É distribuído pela Free Software Foundation (FSF) sob os termos da licença GNU GPL, disponível para sistemas operativos UNIX e Linux e certos sistemas operativos derivados tais como o Mac OS X.

### Pip

pip é um sistema de gerenciamento de pacotes padrão de facto usado para instalar e gerenciar pacotes de software escritos em Python. Muitos pacotes podem ser encontrados na fonte padrão para pacotes e suas dependências - Python Package Index (PyPI).

### Git

Git é um sistema de controle de versões distribuído, usado principalmente no desenvolvimento de software, mas pode ser usado para registrar o histórico de edições de qualquer tipo de arquivo (Exemplo: alguns livros digitais são disponibilizados no GitHub. O Git foi inicialmente projetado e desenvolvido por Linus Torvalds para o desenvolvimento do kernel Linux, mas foi adotado por muitos outros projetos.

### OpenJDK

OpenJDK ("Open Java Development Kit") é uma implementação livre e gratuita da plataforma Java, Edição Standard ("Java SE"). É o resultado dos esforços da Comunidade Java para a evolução atemporal da linguagem. Serve como incubadora de novas ideias que normalmente são implementadas no JDK comercial da Oracle para serem rentabilizadas posteriormente. É uma implementação licenciada pela GNU GPL versão 2 com excepção de linguagem. OpenJDK é a referência oficial de implementação desde a versão 7.

### Visual Studio Code

O Visual Studio Code é um editor de código-fonte desenvolvido pela Microsoft para Windows, Linux e macOS. Ele inclui suporte para depuração, controle de versionamento Git incorporado, realce de sintaxe, complementação inteligente de código, snippets e refatoração de código. Ele é customizável, permitindo que os usuários possam mudar o tema do editor, teclas de atalho e preferências.

### .NET

.NET (antigamente .NET Core) é um framework livre e de código aberto para os sistemas operacionais Windows, Linux e macOS. É um sucessor de código aberto do .NET Framework. O projeto é desenvolvido principalmente pela Microsoft e lançado com a Licença MIT.

Referências:<br>
GNU Compiler Collection. Disponível em: https://pt.wikipedia.org/wiki/GNU_Compiler_Collection. Acesso em: 3 dez. 2023.<br>
pip (gerenciador de pacotes). Disponível em: https://pt.wikipedia.org/wiki/Pip_(gerenciador_de_pacotes). Acesso em: 3 dez. 2023.<br>
Git. Disponível em: https://pt.wikipedia.org/wiki/Git. Acesso em: 3 dez. 2023.<br>
OpenJDK. Disponível em: https://pt.wikipedia.org/wiki/OpenJDK. Acesso em: 3 dez. 2023.<br>
Visual Studio Code. Disponível em: https://pt.wikipedia.org/wiki/Visual_Studio_Code. Acesso em: 3 dez. 2023.<br>
.NET. Disponível em: https://pt.wikipedia.org/wiki/.NET. Acesso em: 3 dez. 2023.<br>