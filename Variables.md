# Variables
- 使用variables用于配置一些不用系统间有差异的值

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
- 根据hosts所在的groups设置变量
- 比如设置Boston组中的主机的NTP服务器为ntp.boston.example.com

## 定义在playbook中的变量
- 可以在playbook中直接定义变量
```
- hosts: webservers
  vars:
    http_port: 80
```

## 使用变量: Jinja2
- ansible中使用Jinja2模板系统在playbook中引用变量
- 在template中, 可以访问主机范围内的所有变量, 也可以读取其他主机的变量
```
# 在template中引用
My amp goes to {{ max_amp_value }}

# 直接在playbook中使用
template: src=foo.cfg.j2 dest={{ remote_install_path }}/foo.cfg
```

## YMAL变量
```
- hosts: app_servers
  vars:
    app_path: "{{ base_path }}/22"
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

# 该值可以在playbook中被引用
{{ ansible_local.preferences.general.asdf }}
```
- 如果在play中包含了copy自定义facts文件的任务, 需要重新运行一下setup模块, 不然自定义的fact将在下一次play时才生效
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
- 在fact缓存关闭的情况下, ansible必须在当前play与asdf.example.com通信以得到fact信息
- ansible 1.8以上的版本, 支持保存playbooks运行时收集的facts
- 假设有上千台主机, fact缓存可以被配置每晚运行一次, 一小部分主机的配置可以通过ad-hoc定时运行
- 使用fact缓存, 不同groups之间的机器可以相互引用变量而不用在每次执行playbook时与被引用变量的主机通信
- 为了从fact缓存中获利, 要将gathering设置为smart或explicit, 或在play中将gather_facts设置为false
- ansible自带的cache插件 redis/jsonfile
```
# 配置缓存使用redis
# 目前版本还不支持设置redis的port和password
/etc/ansible/ansible.cfg
[defaults]
gathering = smart
fact_caching = redis
fact_caching_timeout = 86400

# 安装redis
yum install redis
service redis start
pip install redis

# 配置缓存使用jsonfile
/etc/ansible/ansible.cfg
[defaults]
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /path/to/cachedir
fact_caching_timeout = 86400
```

## 注册变量
- 变量的另一个主要用途是保存命令执行的结果
- 执行结果因模块而异, 在运行playbook时使用-v来查看结果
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
- 有些fact, 使用嵌套的数据结构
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
- 使用源码控制来管理playbook, 一般的变量公用, 一些敏感的变量私有
- 将某些敏感变量从playbook中分离出来, 存放在其他文件中
```
---
# 变量文件 vars/external_vars.yml
somevar: somevalue
password: magic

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
- 还可以通过命令行传递变量, 在运行通用版playbook时比较有用
```
# eg.
ansible-playbook release.yml --extra-vars "version=1.23.45 other_variable=foo

# playbook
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

## 变量优先级
- 考虑好在哪里定义变量, 不要使用相同的变量
- 变量优先级如下, 优先级从高到低
- extra vars (在命令行中使用 -e)优先级最高
- 然后是在inventory中定义的连接变量(比如ansible_ssh_user)
- 接着是大多数的其它变量(命令行转换,play中的变量,included的变量,role中的变量等)
- 然后是在inventory定义的其它变量
- 然后是由系统发现的facts
- 然后是 "role默认变量", 这个是最默认的值,很容易丧失优先权

## 变量范围
- Global: 配置文件, 环境变量, 命令行参数
- Play: play和它所包含的结构, vars entries (vars; vars_files; vars_prompt), role defaults and vars.
- Host: variables directly associated to a host, like inventory, include_vars, facts or registered task outputs

## 变量示例
```
# 1. group_vars/all, site wide defaults
---
# file: /etc/ansible/group_vars/all
# this is the site wide default
ntp_server: default-time.example.com

# 2. regional信息放在group_vars/region
---
# file: /etc/ansible/group_vars/boston
ntp_server: boston-time.example.com

# 3. host指定的变量
---
# file: /etc/ansible/host_vars/xyz.boston.example.com
ntp_server: override.example.com
```
- role的默认变量放在roles/x/defaults/main.yml
```
---
# file: roles/x/defaults/main.yml, ansible中其他变量都可以覆盖这个变量
# if not overridden in inventory or as a parameter, this is the value that will be used
http_port: 80
```
- roles/x/vars/main.yml中的变量不会被inventory值覆盖
```
---
# file: roles/x/vars/main.yml
# this will absolutely be used in this role
http_port: 80

# 覆盖role提供的默认值
roles:
   - { role: apache, http_port: 8080 }
```