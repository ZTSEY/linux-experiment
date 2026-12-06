# Linux 常用命令
## 目录操作
pwd        # 查看当前所在路径
ls         # 列出目录内容
ls -l      # 长格式查看详细信息
cd 目录名   # 切换目录
mkdir test # 创建文件夹
rmdir test # 删除空文件夹

## 文件操作
touch a.txt      # 创建空文件
cat a.txt        # 查看文件内容
cp 源文件 目标位置 # 复制文件
mv 源 目标       # 移动文件 / 重命名
rm a.txt         # 删除文件

## 权限、用户
chmod 755 test.sh  # 修改文件权限
whoami             # 查看当前登录用户

## 进程、系统信息
ps aux        # 查看系统进程
top           # 动态查看资源占用
clear         # 清空终端屏幕

## 其他常用
history       # 查看历史输入的命令
man ls        # 查看 ls 命令帮助文档
