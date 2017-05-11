# 安装
- [官方文档](http://docs.ansible.com/ansible/intro_installation.html)
## 1. yum
```
yum install epel-release  
yum install ansible
```

## 2. apt
```
apt-get install software-properties-common  
apt-add-repository ppa:ansible/ansible  
apt-get update  
apt-get install ansible
```

## 3. pip
```
pip install ansible
```

# 主要命令

```
# 1. ansible
# 默认使用command模块
Usage: ansible <host-pattern> [options]

# 2. ansible-playbook, 读取playbook, 执行相应任务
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
- [官方文档](http://docs.ansible.com/ansible/intro_getting_started.html)
```
# 1. 编辑host inventory文件
/etc/ansible/hosts  
ubuntu.test.com  
fedora.test.com

# 2. 使用SSH keys认证, 配置ssh-agent
ssh-agent bash  
ssh-add ~/.ssh/id_rsa

# 3. ping all nodes
ansible all -m ping
ansible localhost -m ping

# 4. ansible试图将当前用户用于远程连接
# 使用指定的远程用户执行任务 -u
ansible all -m ping -u bruce

# 使用bruce,切换到root
ansible -m ping -u bruce -b

# 使用bruce,切换到batman
ansible all -m ping -u bruce -b --become-user batman

# 5. run a live command
ansible all -a "/bin/echo hello"
```
# 主机指纹检测
- 默认检测host key, 可以修改/etc/ansible/ansible-cfg, 也可以写入环境变量
```
host_key_checking = False
export ANSIBLE_HOST_KEY_CHECKING=False
``` 

# Host and Group
- [官方文档](http://docs.ansible.com/ansible/intro_inventory.html)
## inventory文件
```
/etc/ansible/hosts

mail.example.com

[webservers]
foo.example.com
bar.example.com

[dbservers]
one.example.com
two.example.com
three.example.com

# 指定ssh端口
mail.example.com:2110

# 别名
jumper ansible_port=5555 ansible_host=192.168.2.100

# 分组
[webservers]
www[a:f].example.com
www[01:05].example.com
webserver1
webserver2
webserver3     ansible_connection=ssh      ansible_user=batman

# 主机变量
[atlanta]
host1     http_port=80     maxRequestsPerChild=808

# 组变量
[atlanta:vars]
ntp_server=ntp.atlanta.example.com
proxy=proxy.atlanta.example.com

# 组与组的包含关系, 组变量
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

## 默认组
- all: 包含所有主机
- ungrouped: 包含所有不在任意组中的主机

## 将主机/组和变量分离
eg. 假设有主机foosball,在webservers和raleigh组中, 文件结构如下
```
/etc/ansible/hosts  
/etc/ansible/host_vars/foolsball
/etc/ansible/group_vars/raleigh
/etc/ansible/group_vars/webservers

# eg. /etc/ansible/group_vars/webservers内容
---
ntp_server: acme.example.org
database_server: storage.example.org

# 或者为主机/组创建单独的目录
/etc/ansible/group_vars/raleigh/db_settings
/etc/ansible/host_vars/foolsball/db_settings
```
## 库文件参数列表
### 主机连接
- ansible_connection smart/ssh/paramiko

### ssh连接
- ansible_host 连接的主机名
- ansible_port ssh端口号, 默认22
- ansible_user 默认ssh用户名
- ansible_ssh_pass ssh密码(使用加密后的)
- ansible_ssh_private_key_file 指定用于ssh连接的私钥文件
- ansible_ssh_common_args 
- ansible_sftp_extra_args
- ansible_scp_extra_args
- ansible_ssh_extra_args
- ansible_ssh_pipelining
- ansible_ssh_executable

### 提升权限
- ansible_become
- ansible_become_method
- ansible_become_user
- ansible_become_pass

### 远程主机环境参数
- ansible_shell_type
- ansible_python_interpreter
- ansible_*_interpreter
- ansible_shell_executable

### eg.
```
some_host         ansible_port=2222     ansible_user=manager
aws_host          ansible_ssh_private_key_file=/home/example/.ssh/aws.pem
freebsd_host      ansible_python_interpreter=/usr/local/bin/python
ruby_module_host  ansible_ruby_interpreter=/usr/bin/ruby.1.9.3
```
## 非ssh连接类型
### local
- 本地连接

### docker
- 使用本地docker客户端连接到docker容器
- 使用以下参数
- ansible_host 容器名
- ansible_user 在容器中进行操作的用户名, 必须已存在在容器中
- ansible_become
- ansible_docker_extra_args

### docker示例
```
- name: create jenkins container
  docker_container:
    docker_host: myserver.net:4243
    name: my_jenkins
    image: jenkins

- name: add container to inventory
  add_host:
    name: my_jenkins
    ansible_connection: docker
    ansible_docker_extra_args: "--tlsverify --tlscacert=/path/to/ca.pem --tlscert=/path/to/client-cert.pem --tlskey=/path/to/client-key.pem -H=tcp://myserver.net:4243"
    ansible_user: jenkins
  changed_when: false

- name: create directory for ssh keys
  delegate_to: my_jenkins
  file:
    path: "/var/jenkins_home/.ssh/jupiter"
    state: directory
```

# 动态库 
- [官方文档](http://docs.ansible.com/ansible/intro_dynamic_inventory.html)
## cobbler外部库脚本

## AWS EC2外部库脚本

## OpenStack外部库脚本

## 其他

# Patterns
- [官方文档](http://docs.ansible.com/ansible/intro_patterns.html)
```
ansible <pattern_goes_here> -m <module_name> -a <arguments>

# eg.
ansible webservers -m service -a "name=httpd state=restarted"

# 匹配所有主机
all
*

# 匹配特定主机或主机集合
one.example.com
one.example.com:two.example.com
192.0.2.50
192.0.2.*

# 组匹配, 逻辑或、与、非
# 1. 在webservers或dbservers中
webservers:dbservsers

# 2. 同时在webservers和dbservers中
webservers:&dbserevers 

# 3. 在webservers中但不在dbservers中
webservers:!dbservers   

# 4. 组合
webservers:dbservers:&staging:!phoenix 

# 使用变量, 可以通过ansible-playbook的-e参数指定组(不常用)
webservers:!{{excluded}}:&{{required}}

# 通配符
*.example.com
*.com

# 通配符与组进行逻辑运算
one*.com:dbservers

# 组的切片
webservers[0]
webservers[0:-1]

# 正则表达式, '~'开头
~(web|db).*\.example\.com

# 排除某些主机, 使用--limit
ansible-playbook site.yml --limit datacenter2

# @, 从一个文件中读取主机列表
ansible-playbook site.yml --limit @retry_hosts.txt
```

# Ad-Hoc命令
- [官方文档](http://docs.ansible.com/ansible/intro_adhoc.html)
- 只想迅速执行, 不用保存的命令

## 并发和shell命令
```
# -f 指定一次执行10个, 可以在配置文件中设置
ansible atlanta -a "/sbin/reboot" -f 10

# -m 指定模块(默认使用command模块), -a 指定参数
# 默认的command不支持管道或重定向, 可以使用shell模块
ansible atlanta -m shell -a 'echo $TERM'
```

## 文件/目录操作
```
# copy模块, 传送文件到远程主机
ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"

# file模块, 修改文件所有者/权限
ansible all -m file -a "dest=/tmp/hosts mode=600 owner=batman group=batman"

# copy模块也可以指定
ansible all -m copu -a "src=/etc/hosts dest=/tmp/hosts mode=600 owner=batman group=batman"

# 使用file模块创建目录, 相当于mkdir -p
ansible all -m file -a "dest=/path/to/c mode=755 owner=batman group=batman state=directory"

# 递归地删除目录和文件
ansible all -m file -a "dest=/path/to/c state=absent"
```

## 包管理
- 有特定的模块对应yum和apt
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
# 添加/管理用户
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
- 时间较长的操作可以被放在后台执行, 稍后查看其状态
```
# 最多运行3600s -B 3600, 不轮询 -P 0
ansible all -B 3600 -P 0 -a "/usr/bin/long_running_operation --do-stuff"

# 最多运行1800s,每60s查看一下状态
ansible all -B 1800 -P 60 -a "/usr/bin/long_running_operation --do-stuff"
```

## 收集Facts
- 收集系统信息, 可用于执行带条件的任务
```
ansible all -m setup
```
