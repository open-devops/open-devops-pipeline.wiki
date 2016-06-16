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





