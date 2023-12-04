Realizamos alterações no visual para o Linux Zero, como mudanças de papéis de parede, mudanças de tema global do Gnome, mudanças nas telas de inicialização e de login.

## Acrescentando os papéis de parede

Na Terminal Page do Cubic, no diretório <code>/usr/share/backgrounds</code> arrastamos os papéis de parede para o ambiente da distro customizada:

![Captura de tela de 2023-12-02 17-10-15](https://github.com/italovin/linuxzero-so/assets/141502370/af9e4e6d-9d00-42de-bd7d-0ab5143b8193)

Agora, em <code>/usr/share/gnome-background-properties</code> criamos um xml com <code>touch zero-wallpapers.xml</code> para configurarmos papéis de parede para aparecem no segmento de opções de escolha na janela de personalização do background. Digitamos o seguinte para acrescentarmos 4 backgrounds às opções:
![Captura de tela de 2023-12-03 11-04-38](https://github.com/italovin/linuxzero-so/assets/141502370/e6f2c78c-f463-46ff-9260-2a6b8e1cb2a2)

## Mudando o tema e papel de parede padrão

Em <code>/usr/share/glib-2.0/schemas/10_ubuntu-settings.gschema.override</code>, utilizando o editor nano, alteramos os parâmetros picture-uri e picture-uri-dark em org.gnome.desktop.background para o caminho do background 61277.jpg dos papéis de parede adicionados anteriormente:

![Captura de tela de 2023-12-04 13-53-03](https://github.com/italovin/linuxzero-so/assets/141502370/91a36613-206a-4b4f-bd26-5b894b8896c9)

No segmento org.gnome.desktop.interface:ubuntu alteramos gtk-theme, icon-theme e cursor-theme para 'Yaru-blue-dark' e color-scheme para 'prefer-dark'. Salvamos o documento com <code>Ctrl+X</code> e depois 'S': 

![Captura de tela de 2023-12-04 13-54-11](https://github.com/italovin/linuxzero-so/assets/141502370/24e3d7a8-46ce-4be8-ae4b-4895bfd7ce3f)


Depois disso, executamos <code>glib-compile-schemas /usr/share/glib-2.0/schemas</code> para recompilarmos os schemas padrão da distro da nossa distro Linux Zero.

## Tela de Inicialização

Alteramos o tema Plymouth para um tema customizado (https://www.gnome-look.org/p/1805336). Baixamos e arrastamos os arquivos de linux-penguin.zip para a Terminal Page no caminho <code>/usr/share/plymouth/themes</code> e executamos <code>update-alternatives --set default.plymouth /usr/share/plymouth/themes/linux-penguin/linux-penguin.plymouth</code> e depois <code>update-initramfs -u</code>. Basta alterarmos também a logo de <code>/usr/share/plymouth/ubuntu-logo.png</code>, inserindo uma com o mesmo nome.

![VirtualBox_UbuntuVM_04_12_2023_14_10_55](https://github.com/italovin/linuxzero-so/assets/141502370/148fd57c-1220-462a-bd35-788ee04f087f)

![VirtualBox_UbuntuVM_04_12_2023_14_11_41](https://github.com/italovin/linuxzero-so/assets/141502370/5a5f93cb-bac8-4787-b8e8-8c530c85b472)
