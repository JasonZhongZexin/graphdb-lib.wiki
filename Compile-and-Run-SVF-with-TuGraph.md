# To Compile SVF with TuGraph
## Download the required lib and header files
Clone the repository containing the necessary library and headers:
```sh
git clone https://github.com/JasonZhongZexin/graphdb-lib.git
```
## Configuring SVF with the Downloaded Files
After downloading the required library and header files, you need to add their paths to SVF. In the current version, you can do this by following these steps:
1. Move the downloaded header files to ```/usr/local/include```:
```sh
sudo mv graphdb-lib/include/* /usr/local/include/
```
2. Since ```lgraph_client_cpp_rpc``` is a large file managed by ```Git LFS```, you need to use git-lfs to pull it properly.
```sh
# install git-lfs
sudo apt install git-lfs
# Install Git LFS (required for handling large files)
sudo apt install git-lfs

# Initialize Git LFS (only needed once per system)
git lfs install

# Pull the actual large files managed by Git LFS
# (Make sure you're in the root directory of the Git repository)
git lfs pull
```
3. Modify the main ```CMakeLists.txt``` file:
* Go to line 137.
* Update the lgraph_client_cpp_rpc path configuration with the path to your liblgraph_client_cpp_rpc.so file.
## Compiling SVF with TuGraph
Once you have completed the steps above, you should be able to successfully compile SVF with TuGraph.

## Run TuGraph on your local machine
TuGraph offers multiple deployment options. Here, I recommend running it with Docker. For other deployment options, you can refer to the official documentation via this [link](https://tugraph.tech/docs/tugraph-db/en/4.5.1/installation&running/environment).
### Installed TuGraph via docker 
The official TuGraph images are hosted on [DockerHub](https://hub.docker.com/u/tugraph) and can be downloaded and used directly.
To install and start the TuGraph database, follow these steps:
1. Pull the Docker image that matches your environment.
For example, to pull the Docker image for Ubuntu 18.04:
```sh
docker pull tugraph/tugraph-runtime-ubuntu18.04:latest
```
2. Start the Docker container.
```sh
sudo docker run -d -p 7070:7070 -p 7687:7687 -p 9090:9090 \
    -v /home/zexin/dev/tugraph/data:/var/lib/lgraph/data \
    -v /home/zexin/dev/tugraph/log:/var/log/lgraph_log \
    --name tugraph_db tugraph/tugraph-runtime-ubuntu18.04:latest \
    tail -f /dev/null
```
3. Access the Docker container.
```sh
sudo docker exec -it tugraph_db  /bin/bash 
```
4. Start the TuGraph database service inside the container. 
```sh
lgraph_server -c /usr/local/etc/lgraph.json -d start
```

Now you are able to write your SVF Graphs to TuGraph with the options ```-writer2db```.

