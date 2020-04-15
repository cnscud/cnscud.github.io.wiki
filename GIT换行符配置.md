[https://kuanghy.github.io/2017/03/19/git-lf-or-crlf](https://kuanghy.github.io/2017/03/19/git-lf-or-crlf)

## 推荐配置

如果涉及到在多个系统平台上工作，推荐将 git 做如下配置：
<ac:macro ac:name="code"><ac:plain-text-body><![CDATA[$ git config --global core.autocrlf input 
$ git config --global core.safecrlf true 

]]></ac:plain-text-body></ac:macro>

&nbsp;

<div class="language-plaintext highlighter-rouge">
<div class="highlight">
<pre class="highlight"><span style="font-size: 10.0pt;font-family: Arial , Helvetica , FreeSans , sans-serif;">也就是让代码仓库使用统一的换行符(LF)，如果代码中包含 CRLF 类型的文件时将无法提交，需要用&nbsp;</span>`dos2unix`<span style="font-size: 10.0pt;font-family: Arial , Helvetica , FreeSans , sans-serif;">&nbsp;或者其他工具手动转换文件类型。当然，可以根据自己的需要进行更为合适的配置！</span></pre>

<span style="color: rgb(255,0,0);">设置<span style="font-size: 10.0pt;">autocrlf 为</span><span style="font-size: 10.0pt;">false也是可以的, 不过要求新建的文件都是默认为LF才行. 所有人都是这样要求.</span></span>
</div></div>

&nbsp;

**<span style="color: rgb(51,102,255);">对于Shell项目, 目前服务器是Linux, 所以要求换行符为 LF, 否则执行命令会出错</span>**

**<span style="color: rgb(51,102,255);">
</span>**

## <span style="color: rgb(0,0,0);">**GIT配置说明**</span>

**<span style="color: rgb(51,102,255);">&nbsp;</span>**

跨平台协作开发是常有的，不统一的换行符确实对跨平台的文件交换带来了麻烦。最大的问题是，在不同平台上，换行符发生改变时，Git 会认为整个文件被修改，这就造成我们没法&nbsp;`diff`，不能正确反映本次的修改。还好 Git 在设计时就考虑了这一点，其提供了一个&nbsp;`autocrlf`&nbsp;的配置项，用于在提交和检出时自动转换换行符，该配置有三个可选项：

*   <span>true:</span>&nbsp;提交时转换为 LF，检出时转换为 CRLF
*   <span>false:</span>&nbsp;提交检出均不转换
*   <span>input:</span>&nbsp;提交时转换为LF，检出时不转换

**<span style="color: rgb(51,102,255);">&nbsp;</span>**

用如下命令即可完成配置：
<ac:macro ac:name="code"><ac:parameter ac:name="language">bash</ac:parameter><ac:plain-text-body><![CDATA[# 提交时转换为LF，检出时转换为CRLF 
git config --global core.autocrlf true 
# 提交时转换为LF，检出时不转换 
git config --global core.autocrlf input 
# 提交检出均不转换 
git config --global core.autocrlf false]]></ac:plain-text-body></ac:macro>

&nbsp;

如果把 autocrlf 设置为 false 时，那另一个配置项&nbsp;`safecrlf`&nbsp;最好设置为&nbsp;<span>ture</span>。该选项用于检查文件是否包含混合换行符，其有三个可选项：

*   <span>true:</span>&nbsp;拒绝提交包含混合换行符的文件
*   <span>false:</span>&nbsp;允许提交包含混合换行符的文件
*   <span>warn:</span>&nbsp;提交包含混合换行符的文件时给出警告

**<span style="color: rgb(51,102,255);">&nbsp;</span>**

配置方法：
<ac:macro ac:name="code"><ac:parameter ac:name="language">bash</ac:parameter><ac:plain-text-body><![CDATA[# 拒绝提交包含混合换行符的文件 
git config --global core.safecrlf true 
# 允许提交包含混合换行符的文件 
git config --global core.safecrlf false 
# 提交包含混合换行符的文件时给出警告 
git config --global core.safecrlf warn 

]]></ac:plain-text-body></ac:macro>

&nbsp;

**<span style="color: rgb(51,102,255);">&nbsp;</span>**

<div class="language-plaintext highlighter-rouge">
<div class="highlight">
<pre class="highlight">&nbsp;</pre></div></div>

**<span style="color: rgb(51,102,255);">
</span>**