## dependencies

- python3
- cwltool `pip install cwlref-runner` 
- docker (alternatively, you can use udocker, singularity, or `--no-container` mode when you have no root privileges. See [Tips section](https://github.com/yyoshiaki/VIRTUS#tips).)
- STAR requires about 37Gb RAM.

## Install

### VIRTUS

1. install cwltool

```
pip install cwlref-runner
```

In detail, check out [the cwltool website](https://github.com/common-workflow-language/cwltool).

2. Setup docker

Setup [docker](https://www.docker.com/). If you are using Mac, increase the memory limit above 40Gb([Documentation](https://docs.docker.com/docker-for-mac/#resources)).

3. Clone VIRTUS.
```
git clone https://github.com/yyoshiaki/VIRTUS
```

You can add `./VIRTUS/bin` to `PATH` in `.zshrc` or `.bashrc` etc.

4. Version confirmation

`Tool --help` will tell you the version. ex. `VIRTUS.PE.cwl --help`

### VIRTUS wrapper

VIRTUS wrapper uses Python3 and several packages. To manage python and packages, anaconda is useful.

1. install Python packages

```
pip install numpy pandas scipy statsmodels seaborn
```

just it.