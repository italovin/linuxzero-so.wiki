## Ferramentas pré-instaladas

<p align="justify">Foram instaladas diversos pacotes e programas que servirão de ambiente de desenvolvimento para as mais diversas aplicações e linguagens, como o editor de texto e IDE VS Code, o compilador da linguagem C GNU-GCC, gerenciador de pacotes Python-Pip, o versionador de código Git, o kit de desenvolvimento Java OpenJDK e o kit de desenvolvimento .NET da Microsoft</p>

## Instalação via terminal

Primeiramente, após entrarmos na Terminal Page, iremos instalar diversos programas que estão disponíveis nos repositórios oficiais do Ubuntu. Assim, executamos:
<pre><code>apt update
apt upgrade
apt install gcc python3-pip git openjdk-19-jdk</code></pre>
É importante notarmos que não é precisamos de "sudo" antes desses comandos, já que o terminal virtual entra automaticamente em ambiente root ou de superusuário.
Com isso, instalamos os seguintes programas:<br>
### GNU Compiler Collection

O GNU Compiler Collection (chamado usualmente por GCC) é um conjunto de compiladores de linguagens de programação produzido pelo projecto GNU para construir um sistema operativo semelhante ao Unix livre. Faz parte do sistema operativo GNU e FSF, sendo uma das ferramentas essenciais para manter o software livre, pois permite compilar o código-fonte em binários executáveis para as várias plataformas informáticas mais comuns. É distribuído pela Free Software Foundation (FSF) sob os termos da licença GNU GPL, disponível para sistemas operativos UNIX e Linux e certos sistemas operativos derivados tais como o Mac OS X.

### Pip

pip é um sistema de gerenciamento de pacotes padrão de facto usado para instalar e gerenciar pacotes de software escritos em Python. Muitos pacotes podem ser encontrados na fonte padrão para pacotes e suas dependências - Python Package Index (PyPI).

### Git

Git é um sistema de controle de versões distribuído, usado principalmente no desenvolvimento de software, mas pode ser usado para registrar o histórico de edições de qualquer tipo de arquivo (Exemplo: alguns livros digitais são disponibilizados no GitHub. O Git foi inicialmente projetado e desenvolvido por Linus Torvalds para o desenvolvimento do kernel Linux, mas foi adotado por muitos outros projetos.

### OpenJDK

OpenJDK ("Open Java Development Kit") é uma implementação livre e gratuita da plataforma Java, Edição Standard ("Java SE"). É o resultado dos esforços da Comunidade Java para a evolução atemporal da linguagem. Serve como incubadora de novas ideias que normalmente são implementadas no JDK comercial da Oracle para serem rentabilizadas posteriormente. É uma implementação licenciada pela GNU GPL versão 2 com excepção de linguagem. OpenJDK é a referência oficial de implementação desde a versão 7.


Referências:<br>
GNU Compiler Collection. Disponível em: https://pt.wikipedia.org/wiki/GNU_Compiler_Collection. Acesso em: 3 dez. 2023.<br>
pip (gerenciador de pacotes). Disponível em: https://pt.wikipedia.org/wiki/Pip_(gerenciador_de_pacotes). Acesso em: 3 dez. 2023.<br>
Git. Disponível em: https://pt.wikipedia.org/wiki/Git. Acesso em: 3 dez. 2023.<br>
OpenJDK. Disponível em: https://pt.wikipedia.org/wiki/OpenJDK. Acesso em: 3 dez. 2023.<br>