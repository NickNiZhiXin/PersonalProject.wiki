install pyinstall: pip install PyInstall
pyinstaller -F -w xxx.py
-F 生成单个可执行文件
-w 表示去掉控制台窗口，是gui程序的话需要加上，如果是命令行程序的话那不能加这个选项
-i 可以指定可执行文件的图标，加上图标文件的相对路径

生成的exe文件在一个叫dist的文件夹里，可以单独把这个exe文件拿出来运行，其余文件可以删除
注意：如果py文件里引用了第三方包，需要把第三方包的文件夹放到和打包文件同级目录
