### Pulling the image 📥
While you read the next steps, you can pull the image by running the following command in your terminal:
```bash
docker pull ghcr.io/zowks/epitech-devcontainer:latest
```
*The image is about 5.25GB, so it might take a while...*

---

### Configuration file 📂
In the root of your project, you can either:
- Create a `.devcontainer/` folder and add a `devcontainer.json` file in it.
```
.
└─ .devcontainer/
  └─ devcontainer.json
└─ ...
```

- Or add a `.devcontainer.json` file.
```
.
└─ ...
└─ .devcontainer.json
```

Within this file, simply add the following configuration:
```json
{
    "image": "ghcr.io/zowks/epitech-devcontainer:latest"
}
```

---

### Start the devcontainer 🔌
**Wait here until the first step([Pulling the image 📥](#pulling-the-image-)) is done...**

- For **VSCode users**:

    In VSCode, open the command palette by pressing `Ctrl+Shift+P` or `F1`, and simply select `Dev Container: Reopen in Container`.

- For **Jetbrains IDEs users**:

    Read the [official documentation](https://www.jetbrains.com/help/idea/dev-containers-starting-page.html) carrefully, as it's still tricky to use.

- Using the **Dev Container CLI**:

    Execute the following commands in the root of your project:
    ```bash
    devcontainer up --workspace-folder .
    devcontainer exec --workspace-folder . bash
    ```
    <details>
    <summary>Commands breakdown</summary>

    1. Starts the container. The `--workspace-folder .` flag specifies the current directory as the workspace to mount and to search for the configuration file.
    2. Executes inside the container the `bash` command and connects you to the container's shell. You can replace `bash` with any other command you want to execute. *(`fish` and `zsh` are also pre-installed)*
    </details>
