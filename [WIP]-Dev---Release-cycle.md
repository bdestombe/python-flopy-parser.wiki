1. Bump version number in `./flopymetascript/verion.py`
2. Pycharm -> tag
3. Pycharm -> push
4. Terminal -> 
```zsh
python ./setup.py develop
# run tests
python ./setup.py sdist upload
python ./setup.py bdist_wheel upload
```
