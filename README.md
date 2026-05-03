# Designing Distributed Systems - Textbook Implementation

## Description
This repository contains textbook implementation and source code, that I had produced after reading **Designing Distributed Systems by Brendan Burns**. As I run my kubernetes lab cluster, which is meant for experimentation and learning **Distributed Systems**, source code in this repo is inherently made compatible to work with local k8s lab, manifests for which can be found [here](https://github.com/Jenish-1235/lab).

## Installation

1. Direct usage : You can use the docker images for source code from my public ECR.
```
public.ecr.aws/z3k9g9j9/jenu/lab
```
2. Clone the repo and build the docker images. Make sure to setup the respective Container Registry credentials in your local machine.
```
git clone https://github.com/Jenish-1235/dds-textbook-impl.git
cd dds-textbook-impl

# you can use the build_and_push.sh script to build the docker images and push them to the container registry.
bash build_and_push.sh <registry_url> <registry_username> <registry_password>
```


## Contributing
Feel free to experiment around, produce new alternative understanding and experiments and raise new MRs. To have separations over understanding and keeping tribal knowledge, make a new directory for desired implementation and feel free to contribute into codebase new knowledge. Make sure to contribute to https://gitlab.com/Jenish-1235/dds-textbook-impl/ for your changes to be reflected in the codebase, as github is direct mirror of this repository.
