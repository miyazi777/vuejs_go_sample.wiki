# install
```
curl -fLo ~/.config/nvim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

以下を.config/nvim/init.vimに以下を追記後、:PlugInstall
```
" ---------------
" vim-plug setting
" ---------------
if has('nvim')
  let s:plugin_path = '~/.config/nvim/'
elseif has('gui_macvim')
  let s:plugin_path = '~/.config/nvim/'
endif
if empty(glob(s:plugin_path.'autoload/plug.vim'))
  silent !curl -fLo ~/.config/nvim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
  autocmd VimEnter * PlugInstall
endif

call plug#begin(s:plugin_path.'plugged')
Plug 'sickill/vim-monokai', {'do': 'cp colors/* ~/.config/nvim/colors/'}

Plug 'skywind3000/asyncrun.vim'
" status line
Plug 'itchyny/lightline.vim'
Plug 'machakann/vim-highlightedyank'
call plug#end()
```
