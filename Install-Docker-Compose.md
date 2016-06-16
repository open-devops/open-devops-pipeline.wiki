## Editing Install Docker Compose On CentOS 7

### Install Docker Engine:  
1. Log into your machine as a user with sudo or root privileges.
1. Make sure your existing yum packages are up-to-date.  
  ```
  $ sudo yum update
  ```

1. Add the yum repo.
  ```
  $ sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
  [dockerrepo]
  name=Docker Repository
  baseurl=https://yum.dockerproject.org/repo/main/centos/$releasever/
  enabled=1
  gpgcheck=1
  gpgkey=https://yum.dockerproject.org/gpg
  EOF
  ```

1. Install the Docker package.  
  ```
  $ sudo yum install docker-engine
  ```

### Install Docker Compose:  
1. Go to the [Compose repository release page on GitHub](https://github.com/docker/compose/releases).

1. Follow the instructions from the release page and run the curl command, which the release page specifies, in your terminal.  

  The following is an example command illustrating the format:

  
  ```
  curl -L https://github.com/docker/compose/releases/download/1.8.0-rc1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
  ```

1. Apply executable permissions to the binary:  
  ```
  chmod +x /usr/local/bin/docker-compose
  ```

1. Optionally, install [command completion](https://docs.docker.com/compose/completion/) for the bash and zsh shell.  

  bash  
  Place the completion script in /etc/bash_completion.d/ (/usr/local/etc/bash_completion.d/ on a Mac), using e.g.  
  ```
   curl -L https://raw.githubusercontent.com/docker/compose/$(docker-compose version --short)/contrib/completion/bash/docker-compose > /etc/bash_completion.d/docker-compose
  ```  

  Zsh  
  Place the completion script in your /path/to/zsh/completion, using e.g. ~/.zsh/completion/  
  ```
  mkdir -p ~/.zsh/completion
curl -L https://raw.githubusercontent.com/docker/compose/$(docker-compose version --short)/contrib/completion/zsh/_docker-compose > ~/.zsh/completion/_docker-compose
  ```

  Include the directory in your $fpath, e.g. by adding in ~/.zshrc  
  ```
  fpath=(~/.zsh/completion $fpath)
  ```

  Make sure compinit is loaded or do it by adding in ~/.zshrc  
  ```
  autoload -Uz compinit && compinit -i
  ```

  Then reload your shell
  ```
  exec $SHELL -l
  ```

1. Test the installation.  
  ```
  docker-compose --version
  docker-compose version: 1.7.1
  ``` 



