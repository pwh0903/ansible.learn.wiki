# 安装

## 1.yum
```
yum install epel-release  
yum install ansible
```

## 2.Apt(Ubuntu)
```
apt-get install software-properties-common  
apt-add-repository ppa:ansible/ansible  
apt-get update  
apt-get install ansible
```

## pip
```
pip install ansible
```

# 主要命令
```
# 1. ansible
Usage: ansible <host-pattern> [options]
默认使用command模块

# 2. ansible-playbook 读取playbook,执行相应任务
Usage: ansible-playbook playbook.yml

# 3. ansible-doc
Usage: ansible-doc [options] [module...]
ansible-doc -l
ansible-doc -s apt

# 4. ansible-galaxy 下载第三方模块
Usage: ansible-galaxy [delete|import|info|init|install|list|login|remove|search|setup] [--help] [options] ...

# 5. ansible-pull
Usage: ansible-pull -U <repository> [options]

# 6. ansible-vault 加密playbook文件
Usage: ansible-vault [create|decrypt|edit|encrypt|rekey|view] [--help] [options] vaultfile.yml
```
# Quick Start
## 1.编辑host inventory文件
```
/etc/ansible/hosts  
ubuntu.test.com  
fedora.test.com
```

## 2.使用SSH keys认证,配置ssh-agent
```
ssh-agent bash  
ssh-add ~/.ssh/id_rsa
```

## 3.ping all nodes
```
ansible all -m ping
ansible localhost -m ping
```

## 使用指定的远程用户执行任务 -u
```
ansible all -m ping -u bruce
```

## 使用bruce,切换到root
```
ansible -m ping -u bruce -b
```

## 使用bruce,切换到batman
```
ansible all -m ping -u bruce -b --become-user batman
```

## run a live command
```
ansible all -a "/bin/echo hello"
```


# Host and Group

## inventory文件
/etc/ansible/hosts
```
# 指定ssh端口
mail.example.com:2110

# 别名
jumper ansible-port=5555 ansible_host=192.168.2.100

# 分组
[webservers]
www[a:f].example.com
www[01:05].example.com
webserver1
webserver2
webserver3     ansible_connection=ssh      ansible_user=batman

## 主机变量
[atlanta]
host1     http_port=80     maxRequestsPerChild=808

## 组变量
[atlanta:vars]
ntp_server=ntp.atlanta.example.com
proxy=proxy.atlanta.example.com

## 组与组的包含关系,组变量
[atlanta]
host1
host2

[raleigh]
host2
host3

[southeast:children]
atlanta
raleigh

[southease:vars]
ntp_server=ntp.southeast.example.com
halon_system_timeout=30
self_destruct_countdown=60
escape_pods=2

[usa:children]
southeast
northeast
southwest
northwest

```

# 默认组
- all: 包含所有主机
- ungrouped: 包含所有不在任意组中的主机


# 将主机/组和变量分离
eg. 假设有主机foosball,在webservers和raleigh组中,文件结构如下
```
/etc/ansible/hosts  
/etc/ansible/host_vars/foolsball
/etc/ansible/group_vars/raleigh
/etc/ansible/group_vars/webservers

# 或者为主机/组创建单独的目录
/etc/ansible/group_vars/raleigh/db_settings
/etc/ansible/host_vars/foolsball/db_settings

```

# Patterns
```
ansible <pattern_goes_here> -m <module_name> -a <arguments>
```
eg.
```
ansible webservers -m service -a "name=httpd state=restarted"
```
匹配所有主机
```
all
*
```

## 组合匹配,逻辑或、与、非
```
webservers:dbservsers   # or
webservers:&dbserevers  # and
webservers:!dbservers   # not
webservers:dbservers:&staging:!phoenix  # 组合
```


## 通配符
```
*.example.com
*.com

one*.com:dbservers

webservers[0]
webservers[0:-1]
```

## 正则表达式,'~'开头
```
~(web|db).*\.example\.com
```

## 限制规则
```
ansible-playbook site.yml --limit datacenter2

# 从一个文件中读取主机列表
ansible-playbook site.yml --limit @retry_hosts.txt
```

# Ad-Hoc命令
只想迅速执行,不用保存的命令

## 并发和shell命令
```
# -f 指定一次执行10个
ansible atlanta -a "/sbin/reboot" -f 10
```

## shell模块
```
# -m 指定模块,-a 指定参数
ansible atlanta -m shell -a 'echo $TERM'
```

## 文件/目录操作
```
# copy模块,从server传送文件到client
ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"

# file模块,修改文件所有者,权限
ansible all -m file -a "dest=/tmp/hosts mode=600 owner=batman group=batman"

# copy模块也可以指定
ansible all -m copu -a "src=/etc/hosts dest=/tmp/hosts mode=600"

# 使用file模块创建目录
ansible all -m file -a "dest=/path/to/c mode=755 owner=batman group=batman state=directory"

# 递归地删除目录和文件
ansible all -m file -a "dest=/path/to/c state=absent"
```

## 包管理
有特定的模块对应yum和apt
```
# 确保包已安装,不需要升级
ansible all -m yum -a "name=wget state=present"

# 确保已安装特定版本的包
ansible all -m yum -a "name=wget-1.5 state=present"

# 确保已安装最新版本的包
ansible all -m yum -a "name=wget state=latest"

# 确保包没有被安装
ansible all -m yum -a "name=wget state=absent"
```

## 用户和组
```
# 管理用户
ansible all -m user -a "name=foo password=test"

# 删除用户
ansible all -m user -a "name=foo state=absent"
```

## 从版本控制系统部署项目
```
ansible webserver -m git -a "repo=git://foo.example/org/repo.git dest=/srv/myapp version=HEAD"
```

## 管理服务
```
# 确保服务已启动
ansible webserver -m service -a "name=httpd state=started"

# 重启服务
ansible webserver -m service -a "name=httpd state=restarted"

# 确保服务已停止
ansible webserver -m service -a "name=httpd state=stopped"
```

## 有时间限制的后台操作
时间较长的操作可以被放在后台执行,稍后查看其状态
```
# 最多运行3600s -B 3600, 不轮询 -P 0
ansible all -B 3600 -P 0 -a "/usr/bin/long_running_operation --do-stuff"

# 最多运行1800s,每60s查看一下状态
ansible all -B 1800 -P 60 -a "/usr/bin/long_running_operation --do-stuff"

```

## 收集Facts
收集系统信息,可用于执行带条件的任务
```
ansible all -m setup
```
