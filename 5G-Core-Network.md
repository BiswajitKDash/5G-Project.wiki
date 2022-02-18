Original document website [oai-cn5g-fed>Repository](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/master/docs/BUILD_IMAGES.md)

# 1. Retrieve the correct network function branches

## 1.1 You are interested on a very stable version.
**- This will bring the master/ stable version of the modules**

- Clone directly on the latest release tag

$ `git clone --branch v1.3.0 https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git`

$ `cd oai-cn5g-fed`
- we can check the item lists in this folder/directory by using below command. It will show the items that are in this link [https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git).

$ `ls`

- If you forgot to clone directly to the latest release tag

$ `git checkout -f v1.3.0`

- Synchronize all git submodules

$ `./scripts/syncComponents.sh`

![image](https://user-images.githubusercontent.com/99684438/154719102-49c7505f-e7d5-4c18-b73a-87803e49bfd0.png)


## 1.2. You are interested on the latest features.
**- This will bring the develop branch/ latest version of all sub-modules**

- Clone directly on the latest release tag

$ `git clone --branch v1.3.0 https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git`

$ `cd oai-cn5g-fed`
- we can check the item lists in this folder/directory by using below command. It will show the items that are in this link [https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git).

$ `ls`

- On an existing repository, resync to the last `master` commit

$ `git fetch --prune`

$ `git checkout master`

$ `git rebase origin/master`

![image](https://user-images.githubusercontent.com/99684438/154720452-30b21b0d-5f49-4fe8-9bdd-1b9f6e8097c1.png)

- Synchronize all git submodules

```shell
./scripts/syncComponents.sh --nrf-branch develop --amf-branch develop \

                              --smf-branch develop --spgwu-tiny-branch develop \

                              --ausf-branch develop --udm-branch develop \

                              --udr-branch develop --upf-vpp-branch develop \

                              --nssf-branch develop
```


![image](https://user-images.githubusercontent.com/99684438/154722139-c20a91cf-9200-4edc-8fcd-b40549203ff5.png)


***

## 2. Build AMF Image
- On a Ubuntu 18.04 Host

$ ```docker build --target oai-amf --tag oai-amf:latest --file component/oai-amf/docker/Dockerfile.amf.ubuntu18 component/oai-amf```

