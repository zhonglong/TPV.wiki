### 十二月二十六日

PDF文件页数，有两种计算方法：
1.	查找“/Count ”，后面的数字就是页数，但有的文档可以找到多处，一般取最大的那个；
2.	查找“/Type /Page\n”并计数，注意“/Type /Page”后面必须加换行，否则会把“/Type /Pages”也给算进来；

PDF可以直接用 Notepad++ 打开，我试了几个文件，这两种方法都是靠谱的。

### 十二月十八日

10.0.0.2服务器上按 https://github.com/mnvx/lowrapper 搭建转码测试环境，Ubuntu自带LibreOffice确认可用。
地址：http://10.0.0.2/lowrapper/examples/index.html 

另外，确认此方案在Windows上也是可行的，需要先安装LibreOffice（ https://zh-cn.libreoffice.org/download/libreoffice-still/ ），
用默认安装路径，C:\Program Files\LibreOffice，
区分Windows和Linux只需要在创建Converter类时指定不同参数：

    $converter = (PHP_OS == 'WINNT') ? new Converter('"C:\\Program Files\\LibreOffice\\program\\soffice.exe"') : new Converter();
