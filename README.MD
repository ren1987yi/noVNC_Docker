# noVNC Docker build文件


1. 项目结构

[Project Root]
    │  build_docker_amd64.bat
    │  build_docker_arm64.bat
    │  Dockerfile-amd64
    │  Dockerfile-armv8
    │  
    └─[src]
        ├─[noVNC]
        │  │  ......
        │
        └─[websockify]
            │  ......
  
2. Docker Image 构建

- *build_docker_amd64.bat* : x64 docker
- *build_docker_arm64.bat* : ArmV8 docker

