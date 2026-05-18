# zshrc_WSL

Configuração pessoal de `.zshrc` para uso com Zsh, Oh My Zsh e WSL/Linux. O arquivo define o tema `robbyrussell`, carrega o plugin `git` e adiciona aliases e funções para facilitar tarefas frequentes no terminal.

## Recursos

- Configuração básica do Oh My Zsh.
- Alias para clonar repositórios, recarregar o shell e abrir arquivos de configuração.
- Função `vai` para executar `git add`, `git commit` e `git push` em sequência.
- Funções para criar repositórios GitHub com `gh`.
- Atalhos para busca de arquivos e pastas com `find` e `fzf`.
- Ajustes para Python, Neovim, Chrome e comportamento do dock GNOME.

## Uso

Copie ou adapte o conteúdo de `.zshrc` para o arquivo `~/.zshrc` do seu ambiente.

Depois, recarregue o shell:

```sh
source ~/.zshrc
```

## Dependências

Alguns comandos dependem de ferramentas externas instaladas:

- `zsh`
- `oh-my-zsh`
- `git`
- `gh`
- `fzf`
- `vim` ou `nvim`
- `google-chrome`
- `dconf`
