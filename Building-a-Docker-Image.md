- Docker works by making use of something called containers and images. To know more about this, refer [this page](https://www.docker.com/resources/what-container/). 
- Create your own folder on the lab machine so you can save your work. Also, just to be sure, upload your work to your personal Github account before you leave the lab.
- Open a terminal window by pressing `Ctrl + Alt + T`. In the terminal window, navigate to your folder using cd command.
- If `git` is not installed in your system, run this command to install it:
```console
sudo apt-get install git
```
- This repository contains a dockerfile named `noetic_dockerfile.Dockerfile` in the `docker` directory. Run the following command to download the repository to your system:
```console
git clone https://github.com/ENRE467/Getting_Started.git
```
- Navigate to docker folder which is inside Getting_Started folder. Use `cd` to navigate inside the docker folder:
```console
cd Getting_Started/docker
```
- To build an image from the given dockerfile, run this command:
```console
DOCKER_BUILDKIT=1 docker build --build-arg USER=$USER \
             --build-arg UID=$(id -u) \
             --build-arg GID=$(id -g) \
             --build-arg PW=docker \
             -t ur3e_image \
             -f noetic_dockerfile.Dockerfile\
             .
```
| Name, Shorthand   | Description                                                                         |
| ----------------- | ----------------------------------------------------------------------------------- |
| `DOCKER_BUILDKIT=1` | Improvement in performance, storage management, feature functionality, and security |
| `--tag`, `-t`     | Name and optionally a tag in the 'name:tag' format                                  |
| `--file`, `-f`    | Name of the Dockerfile (Default is 'PATH/Dockerfile')                               |
| `.`               | `PATH` is the current directory                                                     |
