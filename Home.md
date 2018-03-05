1. 找不到 zhnumber.sty?

    利用 MikTex 或者 TexLive 的包管理机制，可以安装该宏包。 值得一提的是，使用MikTex 的 TexWorks编译， 将自动解决所需的依赖包。 不过请注意的是，由于 CTEX 包过于老旧，目前的模板版本不支持 CTEX，请使用 MikTex和 TexLive 原始发行版解决这些问题。

2. Windows 下如何编译？

    例如，利用MikTex 自带的TexWorks应用里的XeLaTex + MakeIndex + BibTex的编译方式编译main.tex主文件。MikTeX 可以同时自动解决宏包依赖问题。

3. 如何修改源代码？

   理论上你应该修改 dtx 文件，然后重新编译模板生成 cls 和 cfg 文件。但鉴于很多人改模板只是私用，所以你直接该 cls 或者 cfg 文件也可以。
   
4. 已经写了论文了，怎么样只更新模板？

   可以通过下载新版模板包里的ucasthesis.cls、ucasthesis.cfg以及ucasthesis.dtx文件，替换至你的论文目录中完成模板更新；也可以通过下载新版模板后，拷贝入含有写作内容的main.tex,data/figures/ref目录进行更新。如果还发生模板不兼容问题，建议查看下 main.tex文件和cover.tex文件是否也发生了变更。

5. 中文字体如何配置？
理论上来讲，写我们所的学位论文只能用微软的宋体，仿宋，黑体等字体，用mac或linux下的其他字体进行替换是不行的，所以你需要通过以下方法安装微软的版权字体。

这里仅提供一个链接，linux和mac系统可以通过fc-list查看字体配置路径，然后放入字体，设置好权限，最后用fc-cache -fv配置字体缓存。
从网络上搜到的一个可行的字体压缩包为，https://pan.baidu.com/s/1kWx5swB 。

以mac os 为例：
1. brew install fontconfig，安装字体管理工具。
2. 将解压好的windows 字体文件放入 ~/Library/Fonts/ 下。
3. 执行 fc-cache -fv 强制刷新字体缓存，可以看到fc-list里已经配置了微软简体等字体。