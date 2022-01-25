There are three ways to install this on your own server: using npm, cloning this repository, or using Docker.

> Note: make sure you have `node` (>= 16) installed  on your system (unless you plan to use Docker). This varies from computer to computer, but make sure you have the right version installed. Generally, versions older than 12.X don't work properly.

### *RECOMMENDED*
### Option 1: NPM
#### Steps
1) Install the package with npm
```
sudo npm i -g awscibo
```
2) Run the command (learn how to get your token [here](https://github.com/ADawesomeguy/AwesomeSciBo/blob/master/README.md#Notes))
```
MONGO_URI=[MongoDB URI] TOKEN=[Bot Token] awscibo
```

### Option 2: Clone repository
#### Steps
1) Clone repo:
```
git clone https://github.com/ADawesomeguy/AwesomeSciBo.git
```
2) Enter repo and install dependencies
```
cd AwesomeSciBo/bot && npm i
```

3) Run your bot:
```
MONGO_URI=[MongoDB URI] TOKEN=[Bot Token] node awesomescibo.js
```
### Option 3: Docker Hub
#### Steps
1) Run command
```
docker run -e MONGO_URI=[MongoDB URI] -e TOKEN=[Bot Token] --name awscibo -d adawesomeguy/awscibo
```

### Option 4: Dockerfile
#### Steps
1) Clone repo
```
git clone https://github.com/ADawesomeguy/AwesomeSciBo.git
```
2) Enter repo, build, and run Docker image
```
cd AwesomeSciBo
docker build -t awscibo .
docker run -e MONGO_URI=[MongoDB URI] -e TOKEN=[Bot Token] --name awscibo -d awscibo
```