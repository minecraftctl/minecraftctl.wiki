## 查找所有的JVM

您可以通过简单的修改令minecraftctl查找环境中的所有JVM, 这会令查找时间显著增加, 请酌情使用. 在通常情况下我们建议您直接手动指定或者直接将JVM放置在`/usr/lib/jvm/`目录下以提升查找效率.

要改为查找全机的JVM, 修改`/opt/minecraftctl/tools/JvmCheck.sh`中的`find /usr/lib/jvm/ -iregex ".*/bin/java$"`为`find / -iregex ".*/bin/java$`即可.



