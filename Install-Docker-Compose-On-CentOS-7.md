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
  chmod +x /usr/local/bin/docker-compose
  ```



