If you have no experience using the command window, it may be a bit difficult for you. But it's not impossible. Follow each step carefully and you will succeed.

## On Windows

1. Download and install [Miniconda3](https://docs.conda.io/en/latest/miniconda.html).

2. Open Anaconda Prompt and paste the following commands:

    `conda install -y git`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`

***

## On macOS

1. Download and install [Miniconda3](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.pkg).
    - During installation, click on _Change installation location_ button and select _Install only for me_.

2. Open Terminal and paste the following commands:

    `source ~/opt/miniconda/bin/activate`

    `conda init zsh`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`

***

## On Linux

If you use Linux you don't need any explanation. You know what you have to do.