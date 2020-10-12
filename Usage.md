
## Requirements

- For database, [sqlite3](https://www.sqlite.org/download.html) is required. Install it with your favorite package manager in your system.

In **Ubuntu**:

```shell
sudo apt-get install sqlite3
```

In **Archlinux**:

```shell
pacman -S sqlite
```

- For parallel execution support, [intel-tbb](https://github.com/oneapi-src/oneTBB) is required. Install it with your favorite package manager in your system.

In **Ubuntu**:

```shell
echo "deb http://cz.archive.ubuntu.com/ubuntu eoan main universe" | sudo tee -a  /etc/apt/sources.list
sudo apt update
sudo apt install libtbb-dev
```

In **Archlinux**:

```shell
pacman -S tbb
```

- For visualization,

```shell
pip install -r visualization/requirements.txt
```

- For webapp,

```shell
pip install -r Python/requirements.txt
```

## Setup

- Navigate to the root directory of the project and set the environment variable `ECOSYSTEM_ROOT`

```shell
cd Ecosystem
export ECOSYSTEM_ROOT=`pwd`
```
- Import all git submodules

```shell
git submodule update --recursive --remote
```

- Create a **build** directory in `Cpp` and build the project using `CMake`

```shell
cd Cpp & mkdir build & cd build
cmake ..
make
```

- Create folders with the name of required species in the directory of their kingdom.

```shell
mkdir ../../data/json/animal/<animal-species>
mkdir ../../data/json/plant/<plant-species>
```
For example,

```shell
mkdir ../../data/json/animal/deer
mkdir ../../data/json/plant/bamboo
mkdir ../../data/json/animal/lion
```

- Run the setup file generated in the build directory to create/populate required files and databases

```shell
./setup/setup
```

- Open and edit the pre-populated `base.json` and `modify.json` files for the species which were defined earlier. The files will be found inside the directories `data/json/<kingdom>/<species>`

- Create the `keys.json` file in **Python** directory to use/test the webapp. Populate the parameter `API-KEYS` with a list of strings that are to be used as keys.

```shell
cd Python
echo "{ \"API-KEYS\": [\"api-key-2\", \"api-key-1\"] }" > keys.json
```

Replace the `api-key-1` and `api-key-2` with your desired keys.