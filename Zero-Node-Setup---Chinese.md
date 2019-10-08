在你开始前。
通过挖掘它或通过我们网站上列出的交易所之一来获取10K零。
请注意，启动Zeronode会将您的硬币锁定在钱包中，直到禁用zeronode为止。通过从zeronode.conf文件中删除相应的行，可以轻松完成此操作。
锁定的硬币不会显示您的余额。简单钱包已更新为解决此问题，但摇摆钱包当前不会在任何屏幕上显示锁定的硬币。
喝杯咖啡，这将需要一些时间。

设定

第1部分-VPS设置
远程钱包

步骤1-在Digital Ocean，Vultr或您选择的VPS提供商上，使用Ubuntu 16.04或18.04创建VPS。 （数字海洋免费$ 50-https://m.do.co/c/6145b6c5575d）

第2步-使用腻子（https://www.putty.org）或VPS提供商提供的访问控制台以root用户身份登录到VPS。 VPS提供商应提供有关如何执行此操作的说明。

步骤3-输入以下命令，然后按Enter

wget https://raw.githubusercontent.com/zerocurrencycoin/Zero-Scripts/master/zeronode_install.sh

步骤4-输入以下命令，然后按Enter

chmod u + x zeronode_install.sh

步骤5-输入以下命令，然后按Enter

./zeronode_install.sh

此步骤将询问几个问题。当您到达“生成私钥”步骤时，按Enter键以生成一个新密钥，该新密钥将在以后的安装部分2中使用。在脚本的末尾，保存显示的IP和私钥。
VPS和CLI的使用命令

零cli零节点状态

零cli getinfo

零cli零节点计数

零cli零节点列表

设置第2部分-Windows
本地钱包
第1步-使用简单的钱包创建新地址

第2步-向第1步中创建的地址精确发送10,000个零

可以使用现有地址，但是您只需要进行一次10K的交易。余额为10K的地址将不起作用。
步骤3-转到Zeronodes屏幕，然后按Unused Outputs按钮，将其保存到记事本中。

步骤4-按“新建ZN”按钮，填写VPS设置中提供的数据以及步骤3的输出。

在IP字段中，仅输入IP，不包括端口。即127.0.0.1，而不是127.0.0.1:23801。
第5步-重新启动简单钱包

步骤6-检查第1部分中的VPS，以确保它已完成对区块链的同步。在VPS上运行以下命令。

零cli getinfo

查找标记为“块”的线，并将其与块浏览器中的块高度进行比较。 http://insight.zerocurrency.io/insight/。如果VPS处于同步状态，请继续执行下一步。
第7步-转到Zeronodes屏幕，然后在顶部框中单击Zeronode的行，然后按“启动别名”按钮。

设置第2部分-Linux / MacOS
本地钱包
步骤1-使用秋千钱包创建一个新地址

第2步-向第1步中创建的地址精确发送10,000个零

可以使用现有地址，但是您只需要进行一次10K的交易。余额为10K的地址将不起作用。
第3步-使用控制台导航到包含zerod和zero-cli文件的文件夹

步骤4-输入以下命令，然后按Enter

./zero-cli getzeronodeoutputs

结果将如下所示。
[{“ txhash”：“ dce5d151bc02a21f0ea89722548e0b6e0d6b53f81df84d8c0478518cf7365d5a”，“ outputidx”：0}]

步骤5-使用您喜欢的文本编辑器打开文本文件zeronode.conf，此文件的默认位置在下面列出。

Linux：〜/ .zero
MacO：〜/ Library /“应用程序支持” /零/
第6步-使用以下格式，使用先前收集的所有信息更新zeronode.conf文件

<别名> <IP：端口> <零节点专用密钥> <Txhash> <outputidx>

<alias>-您想要给这个零节点的任何名称
<IP：Port>-仅第1部分的VPS的IP，端口23801
<零节点私钥>-第1部分中的私钥
<TxHash>-第2部分第4步中的txhash行
第2部分第4步中的<outputidx> outputidx

添加的最后一行应如下所示：
zn1 127.0.0.1:23801 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0
步骤7-重新启动钱包

步骤8-检查第1部分中的VPS，以确保它已完成同步区块链。在VPS上运行以下命令。

零cli getinfo

查找标记为“块”的线，并将其与块浏览器中的块高度进行比较。 http://insight.zerocurrency.io/insight/。如果VPS处于同步状态，请继续执行下一步。
第9步-使用控制台导航到包含zerod和zero-cli文件的文件夹

步骤10-输入以下命令，然后按Enter

./zero-cli startalias“别名”

<alias>-从第2部分的第6步开始。此命令区分大小写。