````
git clone git@github.com:jstuckey/.dotfiles.git

# link dotfiles
ln -s ~/.dotfiles/bash_profile ~/.bash_profile
ln -s ~/.dotfiles/zshrc ~/.zshrc
ln -s ~/.dotfiles/inputrc ~/.inputrc
ln -s ~/.dotfiles/gitconfig ~/.gitconfig
ln -s ~/.dotfiles/vimrc ~/.vimrc
ln -s ~/.dotfiles/vim ~/.vim
ln -s ~/.dotfiles/nvim ~/.config/nvim
ln -s ~/.dotfiles/tmux.conf ~/.tmux.conf
ln -s ~/.dotfiles/git-completion.bash ~/.git-completion.bash
ln -s ~/.dotfiles/ghostty_config.txt ~/.config/ghostty/config.ghostty
ln -s ~/.dotfiles/herdr_config.toml ~/.config/herdr/config.toml
ln -s ~/.dotfiles/pi_extensions/*.ts ~/.pi/agent/extensions/

# vim plugins
cd vim/bundle
git submodule update --init

# home / end keys
mkdir ~/Library/KeyBindings
ln -s ~/.dotfiles/DefaultKeyBinding.dict ~/Library/KeyBindings/DefaultKeyBinding.dict
````

# disable press and hold
defaults write com.apple.Terminal ApplePressAndHoldEnabled -bool false
defaults write com.microsoft.VSCode ApplePressAndHoldEnabled -bool false
