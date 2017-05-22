# 模块
- ansible自带了很多模块, 可以通过直接执行或被playbook使用
- 用户可以使用自己的模块, 模块可以用来控制系统资源或执行命令、

## 介绍
- 模块是在ansible中做具体工作的部分
- 大部分模块接收key=value作为参数, shell/command模块接收字符串作为参数, 有些模块不接收参数
```
# 命令行直接使用模块
ansible webservers -m service -a "name=httpd state=started"
ansible webservers -m ping
ansible webservers -m command -a "/sbin/reboot -t now"

# playbook中使用模块
- name: restart webserver
  service:
    name: httpd
    state: restarted
```
- 所有模块在技术上都返回JSON格式的数据, 使用命令行或playbook时不用关心
```
# 查看模块的帮助信息
ansible-doc yum

# 列出所有可用的模块
ansible-doc -l
```


