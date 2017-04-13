## Setup and execution

### Python
Assumptions:
* Linux operating system

The data analysis pipeline requires Python 3.6 or above.
If you don't have it on your computer, you can obtain it using `pyenv`.
It is usually best to work inside a `virtualenv` or other sandbox.
Follow the instructions for whichever system you prefer.

Once you have a virtualenv for the project, you can install the necessary packages by running the following command while in the base directory:

    pip install -r requirements.txt

### Docker
Assumptions:
* Linux operating system

Install Docker using the [official instructions](https://docs.docker.com/engine/installation/).
If you want to avoid using `sudo`, follow the instructions on the [Linux Post-installation](https://docs.docker.com/engine/installation/linux/linux-postinstall/#manage-docker-as-a-non-root-user) page.

Build by running the `build` file in the base directory, and run it using by running the `run` file.

> **Note:** In Kyoto University, building is impossible because of the KUINS proxy.
> Until Docker allows network sharing, building must happen outside the university.

Once a container has been built, you can use `docker ps` to find the currently running container, and save any new configurations using `docker commit`.
Make sure to update the `run` file to reflect the container you want to run, and (ideally) add the changes to `Dockerfile`.

Run the `join` file in order to join the currently running container.
This can be useful, for instance, for running some of the data collection or analysis programs.

If permission errors occur on files created inside the docker container (such as when commiting code), you can run the `fix_permissions` script from outside the container in order to make you the owner again.

### LaTeX

Assumptions:
* A functioning [TeXLive](https://www.tug.org/texlive) install, including XeLaTeX and latexmk.

Install the following fonts and have them accessible by TeXLive:

* Linux Libertine O
* Linux Biolinum O
* Deja Vu Sans Mono
* IPA Mincho (明朝)

Alternatively, change the font used in [`masastyle.sty`](reports/thesis/masastyle.sty#L64).