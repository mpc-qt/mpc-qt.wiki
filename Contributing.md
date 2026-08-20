Try to follow the conventions in the code and [make a PR](https://github.com/mpc-qt/mpc-qt/pulls) (pull request).

# Compiling 
See https://github.com/mpc-qt/mpc-qt#compiling

# Enable test builds in your fork
Without having to set up anything, you can modify the code and test your changes in your fork with the automatically generated test builds.

To enable the test builds in your fork, click on the "Actions" tab, and then select "I understand my workflows, go ahead and enable them.".

You will then find the test builds at the bottom of each workflow after every push to your fork (for the flatpak, only to the master branch).

To generate a flatpak test build, modify the file `packaging/flatpak/io.github.mpc_qt.mpc-qt.yml` in your fork and replace
```
modules:
  - name: mpc-qt
    buildsystem: cmake-ninja
    sources:
      - type: git
        url: https://github.com/mpc-qt/mpc-qt.git
        branch: master
```
by
```
modules:
  - name: mpc-qt
    buildsystem: cmake-ninja
    sources:
      - type: git
        url: https://github.com/[your username]/mpc-qt.git
        branch: master
```
Make sure to replace `[your username]` by your actual username.