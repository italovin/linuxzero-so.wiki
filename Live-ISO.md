## Live ISO

Apresentaremos imagens da distro personalizada Linux Zero em Live ISO numa máquina QEMU com frontend virt-manager. O instalador é baseado no conhecido Ubiquity, padrão do Ubuntu. Dessa forma, ao inicializarmos a ISO em um pendrive bootável ou em disco, nos deparamos com a primeira tela.

![Screenshot_20231210_132134](https://github.com/italovin/linuxzero-so/assets/141502370/ee02c59b-3b03-42a6-809d-e81d6ef3c191)

Selecionando o idioma português brasileiro, avançamos para o Linux Zero em Live, ainda não instalado. Entretanto, podemos utilizar livremente os aplicativos pré-instalados na ISO e instalar alguns poucos, desde que não ultrapassem o limite de armazenamento dado em Live ISO.

![Screenshot_20231210_132244](https://github.com/italovin/linuxzero-so/assets/141502370/ff1b3eb6-5637-463e-95dc-493a8939e1e3)

## Instalação da Distro

Apresentaremos os passos de uma instalação padrão de distros que utilizam o instalador Ubiquity. Após escolhermos o idioma para a instalação, escolhemos o layout de teclado adequado.

![Screenshot_20231210_133412](https://github.com/italovin/linuxzero-so/assets/141502370/a314363a-7988-46fb-a1ef-2562f832a10a)

Depois disso, temos as opções de escolhermos uma instalação normal ou uma instalação mínima, que geralmente apresenta menos pacotes instalados. Essa pré-definição de quais pacotes não serão incluídos é feita na configuração do instalador no Cubic. Possuindo conexão à internet, deixamos marcado para instalar atualização durante a instalação e podemos instalar codecs e drivers proprietários adicionais.

![Screenshot_20231210_133434](https://github.com/italovin/linuxzero-so/assets/141502370/6060ac69-edad-4c1e-95d1-0d06ef8c721b)

Na parte de tipo de instalação definimos o particionamento, que pode ser o usual do instalador, geralmente criando uma partição EFI de inicialização, uma partição primária de arquivos que pode incluir arquivos da home e uma configuração de swap em partição ou em arquivo.

![Screenshot_20231210_133506](https://github.com/italovin/linuxzero-so/assets/141502370/da40fc8e-27e5-4dc0-a957-9ce9aef70865)

Escolhemos, depois da configuração anterior, a localização do usuário, que corresponderá automaticamente a uma definição de fuso horário.

![Screenshot_20231210_133555](https://github.com/italovin/linuxzero-so/assets/141502370/4a7cd5a8-2ed1-46bb-943e-3c0191a9e9eb)

Com o fuso horário configurado e a localização, é preciso definir um nome de usuário, que será usuário administrador a priori, junto com uma senha forte e o nome do computador.

![Screenshot_20231210_133619](https://github.com/italovin/linuxzero-so/assets/141502370/f50e16a3-2ae0-4dbe-bfff-532115188080)

Por fim, começamos a instalação da distro Linux Zero.

![Screenshot_20231210_133705](https://github.com/italovin/linuxzero-so/assets/141502370/f47cf77c-94be-40b8-8812-b88465ef60a3)
