### Docker 🐳
To use the [epitech-devcontainer](https://github.com/zowks/epitech-devcontainer), you'll need to have [Docker](https://www.docker.com/)  installed on your machine.
You can check if [Docker](https://www.docker.com/) is already installed by running the following command in your terminal:
```bash
docker --version
```
If a version is displayed <ins>and</ins> the version number is close to the latest version [here](https://docs.docker.com/engine/release-notes/), you can jump to the next [step](#dev-container-).


Otherwise, depending on your operating system, you can follow the official installation guide for:
- [Docker Engine on Linux](https://docs.docker.com/engine/install/)
- [Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Desktop on MacOS](https://docs.docker.com/desktop/setup/install/mac-install/)

**Read the Docker installation steps carefully to avoid any issues.**

*Although it's not recommended, you can also use the [Docker Desktop version for Linux](https://docs.docker.com/desktop/setup/install/linux/)*

---

### Dev Container 📦
This step depends on your IDE/needs:
- If you're using **VSCode**, install the [Dev Container extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) from the marketplace.
- For **JetBrains IDE** users, simply enable the built-in Dev Containers plugin: `Ctrl+Alt+S`>`Plugins`>`Dev Containers` *(note that this is early support and may not work as expected)*.
- If you want to use the container in your **terminal**, you can install the [Dev Container CLI](https://github.com/devcontainers/cli) using your package manager.
- For **other configurations**, please refer to the [official documentation](https://containers.dev/supporting).
