
版权年份信息含义：文件创建年份—文件最后更新年份：

（1）先新建两个版权信息模板：Settings -> Editor -> Copyright -> Copyright Profiles

文件新建模板Copyright-new：

Copyright (c) ${today.year}-${today.year}. All rights reserved.

文件更新模板Copyright-update：

Copyright (c)  $originalComment.match("Copyright \(c\) (\d+)", 1, "-")${today.year}. All rights reserved.

（2）设置版权信息应用：Settings -> Editor -> Copyright

默认工程版版权信息为Copyright-new，

然后新建一条应用范围为All Changed Files，版权信息为Copyright-update。

（3）应用保存文件时自动更新版权信息：Settings -> Tools -> Actions on Save

勾选 Update copyright notice , 建议同时勾选 Optimize imports自动删除无用import包(无效import去除方式有很多种，有设置过即可)