# Building script

```bash
docker pull ubuntu:focal
docker build .
docker tag <image:sha256> vinorcola/pdf-generator:<version>
docker tag <image:sha256> vinorcola/pdf-generator:latest
docker push vinorcola/pdf-generator:<version>
docker push vinorcola/pdf-generator:latest
```
