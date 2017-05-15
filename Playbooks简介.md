# Playbooks
Playbooks是ansible的配置/部署和编排语言, 可以描述希望远程系统执行的策略或者一般IT流程中的步骤
[官方文档](http://docs.ansible.com/ansible/playbooks_intro.html)

# Playbook语言示例
- 使用YAML表示
- 每个playbook由包含一个或多个play的列表组成
- play的目标是将一组主机对应到定义好的规则上, ansible通过taks实现
- 通过将多个play组成一个playbook, 使得编排跨多个机器的部署成为可能, 例如在webserver执行一些任务, 然后在dbserver执行一些任务, 然后再回到webserver执行一些任务...
```
---
- hosts: webservers
  vars:
    http_port: 80
    max_clients: 200
  remote_user: root
  tasks:
  - name: ensure apache is at the latest version
    yum: name=httpd state=latest
  - name: write the apache config file
    template: src=/srv/httpd.j2 dest=/etc/httpd.conf
    notify:
    - restart apache
  - name: ensure apache is running (and enable it at boot)
    service: name=httpd state=started enabled=yes
  handlers:
    - name: restart apache
      service: name=httpd state=restarted
```
- 使用yaml字典形式表示module参数
```
---
- hosts: webservers
  vars:
    http_port: 80
    max_clients: 200
  remote_user: root
  tasks:
  - name: ensure apache is at the latest version
    yum:
      name: httpd
      state: latest
  - name: write the apache config file
    template:
      src: /srv/httpd.j2
      dest: /etc/httpd.conf
    notify:
    - restart apache
  - name: ensure apache is running
    service:
      name: httpd
      state: started
  handlers:
    - name: restart apache
      service:
        name: httpd
        state: restarted
```
- 包含多个play的playbook, plays自上而下按序执行
```
---
- hosts: webservers
  remote_user: root

  tasks:
  - name: ensure apache is at the latest version
    yum: name=httpd state=latest
  - name: write the apache config file
    template: src=/srv/httpd.j2 dest=/etc/httpd.conf

- hosts: databases
  remote_user: root

  tasks:
  - name: ensure postgresql is at the latest version
    yum: name=postgresql state=latest
  - name: ensure that postgresql is started
    service: name=postgresql state=started
```

# 基础
## hosts和users
- 对于每个play, 需要指定执行此play的目标远程主机和用户
- host行: 一个或多个host/group, 或者通配符, 由逗号分隔
```
---
- hosts: webservers
  remote_user: root
```
- remote user也可以根据每个task分别指定
```
---
- hosts: webservers
  remote_user: root
  tasks:
    - name: test connection
      ping:
      remote_user: taskuser
```
- 支持切换用户(task中也支持)
```
---
- hosts: webservers
  remote_user: yourname
  become: yes

- hosts: dbservers
  remote_user: yourname
  tasks:
    - service: name=nginx state=started
      become: yes
      become_method: sudo

- hosts: webservers
  remote_user: yourname
  become: yes
  become_user: postgres

---
- hosts: webservers
  remote_user: yourname
  become: yes
  become_method: su
```

## 任务列表
- 每个play包含一个任务列表, 任务从上到下按序执行, 每次对目标主机执行一个任务, 完成后向下
- 当从上到下运行playbook时, 执行task有错误的主机会被从整个playbook循环中去除, 如果有错, 修改playbook然后重跑就可以了
- 每个task的目标是使用指定的参数执行一个module, 参数可以是变量
- module应该是幂等的, 就是说运行一次和运行多次的影响是一样的
- 每个task应该有一个名字, 用来在playbook的输出中显示
task示例
```
tasks:
  - name: make sure apache is running
    service: name=httpd state=started
```
- command和shell模块是仅有的接受列表形式的参数而不是key=value形式的参数的模块
```
tasks:
  - name: enable selinux
    command: /sbin/setenforce 1
```
- command和shell关心任务的返回码
```
tasks:
  - name: run this command and ignore the result
    shell: /usr/bin/somecommand || /bin/true

tasks:
  - name: run this command and ignore the result
    shell: /usr/bin/somecommand
    ignore_errors: True
```
- 如果参数太长, 可以分成多行
```
tasks:
  - name: Copy ansible inventory file to client
    copy: src=/etc/ansible/hosts dest=/etc/ansible/hosts
            owner=root group=root mode=0644
```
- 可以使用变量作为参数, eg. 假设在var section中定义了vhost变量, 可以这样使用
- 变量同样可以用在模板中
```
tasks:
  - name: create a virtual host file for {{ vhost }}
    template: src=somefile.j2 dest=/etc/httpd/conf.d/{{ vhost }}
```
将所有任务放在一个play中是十分基础的用法, 常使用include: 命令来拆分任务

## Handlers: 有变化时执行操作
- 当module在远程系统做出一个变化, playbook识别到这个变化然后使用一个基本的事件处理系统回应这个变化
- 这个'notify'动作在每个play的tasks的最后被执行, 只执行一次, 即使有多个任务通知它执行

- 当且仅当配置文件改变时, 重启两个应用
- task中notify列出的东西叫handlers
```
- name: template configuration file
  template: src=template.j2 dest=/etc/foo.conf
  notify:
     - restart memcached
     - restart apache
```
- handlers是一组任务, 与一般的任务没什么不同, 用一个全局唯一的名字来引用它们, 仅被notifiers触发, 否则不执
- 在play中所有的任务完成后, handlers执行且只执行一次
```
handlers:
    - name: restart memcached
      service: name=memcached state=restarted
    - name: restart apache
      service: name=apache state=restarted
```
- 2.2以后版本的ansible, handlers可以listen topics, task notify topics
- 将handlers的名字和功能解耦
```
handlers:
    - name: restart memcached
      service: name=memcached state=restarted
      listen: "restart web services"
    - name: restart apache
      service: name=apache state=restarted
      listen: "restart web services"

tasks:
    - name: restart everything
      command: echo "this task will restart the web services"
      notify: "restart web services"
```
- handlers notified within pre_tasks, tasks, and post_tasks sections are automatically flushed in the end of section where they were notified;
handlers notified within roles section are automatically flushed in the end of tasks section, but before any tasks handlers.(不太明白, 稍后看)

# 执行playbook
- 用并行级别10运行playbook
```
ansible-play playbook.yml -f 10
```

## Ansible-Pull
- 如果你想颠倒架构, 让节点主动向中心检查, 而不是中心向节点推送
- ansbile-pull是一个小脚本, 向git checkout配置文件, 并用ansible-playbook执行
- 在将checkout location做了负载均衡的情况下, ansible-pull几乎可以无限扩展

## 小技巧
- ansible-playbook playbook.yml --syntax-check 检查playbook语法
- ansible-playbook playbook.yml --verbose 打印细节信息
- 查看playbook影响的主机 ansible-playbook playbook.yml --list-hosts

