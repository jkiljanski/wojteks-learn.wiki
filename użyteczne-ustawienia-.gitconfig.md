ustawienia ~/.gitconfig:

    [core]
      editor = vim
    	autocrlf = true
    	preloadindex = true
    [color]
      branch = auto
      diff = auto
      status = auto
    [color "branch"]
      current = yellow reverse
      local = yellow 
      remote = green
    [color "diff"]
      meta = yellow bold
      frag = magenta bold
      old = red bold
      new = green bold
    [color "status"]
      added = yellow
      changed = green
      untracked = cyan

    [alias]
      hist = log --pretty=format:'%Cred%h%Creset %C(bold blue)<%an>%Creset%C(yellow)%d%Creset %Cgreen(%cr)%Creset%n%w(80,8,8)%s' --graph
      histfull = log --pretty=format:'%Cred%h%Creset %C(bold blue)<%an>%Creset%C(yellow)%d%Creset %Cgreen(%cr)%Creset%n%w(80,8,8)%s%n' --graph --name-status
      tree = log --graph --oneline --all --decorate	
      show-remotes = remote show origin
      switch-to-master = !git checkout master && git pull

    [merge]
      tool = kdiff3
    [mergetool]
      keepBackup = false
    [rerere]
    	enabled = true
    [push]
    	default = upstream
    [branch]
    	autosetuprebase = always
    [credential]
    	helper = cache --timeout=3600 