# Personalização do Terminal Linux

Este guia apresenta passos para personalizar o terminal Linux, substituindo o Bash pelo Zsh, instalando Oh My Zsh, plugins úteis, fontes com ícones e o tema Powerlevel10k.

Personalização criada pelo canal 'Leo Vargas'
Link: https://www.youtube.com/watch?v=zqrUlHA8jTA&t=193s

## Antes de começar

Atualize todos os pacotes do seu sistema operacional:

```bash
sudo apt update
sudo apt upgrade
```

## Instalando o Zsh

O Linux normalmente vem com o Bash por padrão. Vamos instalar o Zsh e defini-lo como shell padrão.

```bash
sudo apt install zsh
chsh -s $(which zsh)
```

> Observação: será necessário fazer logout e login novamente para que a alteração seja aplicada.

## Instalando Oh My Zsh

Oh My Zsh é um framework open source para gerenciar as configurações do Zsh.

```bash
sudo apt install curl git
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## Plugins do Zsh

### Instalando o zinit

Use o zinit para gerenciar plugins no Zsh.

```bash
bash -c "$(curl --fail --show-error --silent --location https://raw.githubusercontent.com/zdharma-continuum/zinit/HEAD/scripts/install.sh)"
```

Abra o arquivo de configuração do Zsh:

```bash
code ~/.zshrc
```

Adicione as linhas abaixo no final do arquivo:

```bash
zinit light zdharma-continuum/fast-syntax-highlighting
zinit light zsh-users/zsh-autosuggestions
zinit light zsh-users/zsh-completions
```

### Plugins recomendados

- **zsh-syntax-highlighting**
  - Realça comandos enquanto são digitados.
  - Comandos corretos aparecem em verde; comandos com erro aparecem em vermelho.
- **zsh-autosuggestions**
  - Sugere comandos com base no histórico.
  - Ajuda a digitar mais rápido e com menos erros.
- **zsh-completions**
  - Oferece autocompletar para muitos comandos e utilitários.

## Instalando fontes

### Nerd Fonts (ícones)

```bash
mkdir -p ~/.fonts
wget -P ~/.fonts 'https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/BitstreamVeraSansMono.zip'
unzip ~/.fonts/BitstreamVeraSansMono.zip -d ~/.fonts
```

### Fira Code (fonte com ligatures)

```bash
sudo apt install fonts-firacode
```

> Dica: depois de instalar, configure a fonte no terminal e reinicie o aplicativo para ver as mudanças.

## Instalando o tema Powerlevel10k

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

Abra o arquivo `~/.zshrc` e altere o tema:

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Depois, rode a configuração do Powerlevel10k:

```bash
p10k configure
```

## Conclusão

Com essas etapas, seu terminal ficará mais produtivo e visualmente agradável. Personalize os temas e plugins conforme suas preferências para obter a melhor experiência.
