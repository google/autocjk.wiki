Welcome to the autocjk wiki!

This is mostly a place to document install instructions for autocjk.

## Linux

First clone this repo.

```
git clone git@github.com:google/autocjk.git
```
You will also need to install git-lfs to download the large generator files.
```
sudo apt-get install git-lfs
git lfs pull
```
You will also need pip3>=19.0 in order to install tensorflow>=2.3.0. This part is finicky and should be done manually, not through bazel pip requirements.
```
pip3 install --upgrade pip
pip3 install "tensorflow>=2.3.0"
```
You will also need Harfbuzz for font shaping.
```
sudo apt-get install libharfbuzz-bin
```