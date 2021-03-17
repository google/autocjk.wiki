Welcome to the autocjk wiki! 

This is mostly a place to document install instructions for autocjk.

# Installation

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

* MacOS
    * `brew install icu4c` (prerequisite for `harfbuzz`)
        * Then, follow the instructions [here](https://stackoverflow.com/a/48926985) to set the environment variables `ICU_VERSION`, `PYICU_INCLUDES`, and `PYICU_LFLAGS` according to your local version of `icu4c`.
    * `brew install harfbuzz`
* Linux
    * `sudo apt-get install libharfbuzz-bin`

# Usage

MacOS has some quirks:

* You _may_ need to run with `SYSTEM_VERSION_COMPAT=1` before each command, since MacOS and `scipy` have some recent [conflicts](https://github.com/scipy/scipy/issues/13102). 
* You _will_ need to pass `--hb_view_path=<path_to_hbview>` with some commands. 
    * (For example, Homebrew installed `hb-view` at `/usr/local/Cellar/harfbuzz/2.7.4_1/bin/hb-view` on my system.)
* It's hard to tell, but you may need to install some more packages (via Homebrew) for PIL and scipy.
    * Try `brew install libtiff libjpeg webp little-cms2 openblas pybind11.`
    * You also may need to run `pip install --upgrade cython` depending on your local system.
