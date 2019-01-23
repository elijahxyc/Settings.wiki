1. pip install   package
2. pip3 install  package
3. python -m pip install package
4. pip install packagename.whl
5. packagename.py setup
6. python setup.py install
7. Mac上切换python 版本： 
   - 终端执行open ~/.bash_profile.可以看到如下部分内容：bash_profile文件内容,成功安装完成python3.7版本之后，新路径会自动在.bash_profile文件中添加，如果没有，可以自己拷贝以下两行（外部环境变量）到末尾即可。
```
PATH="/Library/Frameworks/Python.framework/Versions/3.6/bin:${PATH}"
export PATH
```
   - 重命名python。alias python="/Library/Frameworks/Python.framework/Versions/3.7/bin/python3.7"。这一步很重要，直接关系到默认启动的python版本
   - 保存并关闭文件，重新打开终端命令行工具，或者执行source ~/.bash_profile。
   - 在终端执行python 检查默认启动版本
