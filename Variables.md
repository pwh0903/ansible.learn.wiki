# Variables
- 使用variables配置一些不用系统间的差异

## 有效的变量名
- 字母/数字/下划线组成
- 字母开头
- 支持字典结构
```
foo:
  field1: one
  field2: two

# 以字典方式引用变量
foo['field1']
foo.field1
```

## 定义在Inventory中的变量

## 定义在playbook中的变量
```
- hosts: webservers
  vars:
    http_port: 80
```

## 使用变量 Jinja2
- ansible中使用Jinja2模板引用变量
- 在template中, 可以访问主机范围内的所有变量, 也可以读取其他主机的变量
```
# 在template中引用
My amp goes to {{ max_amp_value }}

# 直接在playbook中使用
template: src=foo.cfg.j2 dest={{ remote_install_path }}/foo.cfg
```

## 系统信息收集: Facts
- 变量可以来自其他地方, 不是被设置的, 而是被发现的
```
ansible hostname -m setup
```
- 引用facts中的变量
```
{{ ansible_devices.sda.model }}
{{ ansible_nodename }}
{{ ansible_hostname }}
```

## 关闭facts
```
- hosts: whatever
  gather_facts: no
```

## 本地facts(Facts.d)
- facts通常由setup模块自动发现
- 你也可以自己写facts模块
- 也可以使用Facts.d, 本地提供的用户值
- 如果一个远程系统有/etc/ansible/facts.d目录, 这个目录下以.fact结尾的所有文件, 都可以提供本地facts
- 目录可以通过fact_path指定
```
# eg. /etc/ansible/facts.d/preferences.fact
[general]
asdf=1
bar=2

# 收集本地facts
ansible localhost -m setup -a "filter=ansible_local"

# 返回值
"ansible_local": {
        "preferences": {
            "general": {
                "asdf" : "1",
                "bar"  : "2"
            }
        }
 }

# 该值可以被引用
{{ ansible_local.preferences.general.asdf }}
```
- 如果在play中包含了copy自定义facts文件的任务, 需要重新运行以下setup模块, 不然自定义的fact将在下一次play时生效
```
- hosts: webservers
  tasks:
    - name: create directory for ansible custom facts
      file: state=directory recurse=yes path=/etc/ansible/facts.d
    - name: install custom impi fact
      copy: src=ipmi.fact dest=/etc/ansible/facts.d
    - name: re-read facts after adding custom fact
      setup: filter=ansible_local
```

## ansible-version
- ansible_version变量
```
"ansible_version": {
    "full": "2.0.0.2",
    "major": 2,
    "minor": 0,
    "revision": 0,
    "string": "2.0.0.2"
}
```

## fact缓存
- 可以引用其他主机的变量
```
{{ hostvars['asdf.example.com']['ansible_os_family'] }}
```
- 在fact缓存关闭的情况下, ansible必须在当前play与asdf.example.com沟通以得到fact信息
- ansible 1.8以上的版本支持保存playbooks运行时收集的facts
- cache插件 redis/jsonfile
```
# 使用redis
/etc/ansible/ansible.cfg
[defaults]
gathering = smart
fact_caching = redis
fact_caching_timeout = 86400

# 安装redis
yum install redis
service redis start
pip install redis

# 使用jsonfile
/etc/ansible/ansible.cfg
[defaults]
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /path/to/cachedir
fact_caching_timeout = 86400
```

## 注册变量
- 变量的另一个主要用途是保存命令执行的结果
```
- hosts: web_servers

  tasks:

     - shell: /usr/bin/foo
       register: foo_result
       ignore_errors: True

     - shell: /usr/bin/bar
       when: foo_result.rc == 5
```

## 访问复杂变量数据
```
{{ ansible_eth0["ipv4"]["address"] }}
{{ ansible_eth0.ipv4.address }}
{{ foo[0] }}
```

## 魔术变量, 访问其他主机的信息
- hostvars: 访问其他主机的变量, facts
```
{{ hostvars['test.example.com']['ansible_distribution'] }}
```
- group_names: 当前主机所在的组
```
{% if 'webserver' in group_names %}
   # some part of a configuration file that only applies to webservers
{% endif %}
```
- groups: inventory中的所有组, 主机
```
{% for host in groups['app_servers'] %}
   # something that applies to all app servers.
{% endfor %}

# 列出一个组中所有主机的ip
{% for host in groups['app_servers'] %}
   {{ hostvars[host]['ansible_eth0']['ipv4']['address'] }}
{% endfor %}
```
- environment

## 变量文件分离
- 将某些敏感变量存放在其他文件中
```
---

- hosts: all
  remote_user: root
  vars:
    favcolor: blue
  vars_files:
    - /vars/external_vars.yml

  tasks:

  - name: this is just a placeholder
    command: /bin/echo foo
``` 

## 在命令行传递参数
```
---

- hosts: '{{ hosts }}'
  remote_user: '{{ user }}'

  tasks:
     - ...

ansible-playbook release.yml --extra-vars "hosts=vipers user=starbuck"

# JSON形式
--extra-vars '{"pacman":"mrs","ghosts":["inky","pinky","clyde","sue"]}'

# 从JSON文件读取参数
--extra-vars "@some_file.json"
```

## 未完待续
