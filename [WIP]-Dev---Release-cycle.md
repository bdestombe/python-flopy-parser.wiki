0. Bump version number in `./flopymetascript/version.py`
1. Terminal -> 
```zsh
python ./setup.py develop
# run tests
```
2. Pycharm -> tag, with the version number as name
3. Pycharm -> push
4. Terminal -> 
```zsh
python ./setup.py sdist upload
python ./setup.py bdist_wheel upload
```