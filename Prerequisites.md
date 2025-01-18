Before running the solution, ensure you have the following installed:

### 1. Installations
- Install [Docker Desktop](https://www.docker.com/products/docker-desktop)
- Install [Docker Compose](https://docs.docker.com/compose/install/) (if not bundled with Docker Desktop)
- [**For Windows Only**] Install and/or Use [Git Bash](https://git-scm.com/)
- Install Homebrew (if not installed)
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
- Install GNU Parallel
    ```bash
    brew install parallel
    ```
    or
    ```bash
    choco install parallel
    ```

### 2. Verify Installation
    
    ```bash
    docker --version
    docker-compose --version
    dotnet --version
    parallel --version
    ```