# 循环
- 在playbook中使用循环简化工作
[官方文档](http://docs.ansible.com/ansible/playbooks_loops.html)

## 标准循环
- with_items
- 组合使用when和循环时, when语句会分别判断每一个元素
- 循环元素使用 with + _lookup()最为源, 所以任意的lookup()插件都可以作为循环元素的源 
```
- name: add several users
  user:
    name: "{{ item }}"
    state: present
    groups: "wheel"
  with_items:
     - testuser1
     - testuser2

# 引用变量
with_items: "{{ somelist }}"

# 循环的值除了字符串和列表, 还可以是字典
- name: add several users
  user:
    name: "{{ item.name }}"
    state: present
    groups: "{{ item.groups }}"
  with_items:
    - { name: 'testuser1', groups: 'wheel' }
    - { name: 'testuser2', groups: 'root' }
```

## 嵌套循环
- with_nested
```
- name: give users access to multiple databases
  mysql_user:
    name: "{{ item[0] }}"
    priv: "{{ item[1] }}.*:ALL"
    append_privs: yes
    password: "foo"
  with_nested:
    - [ 'alice', 'bob' ]
    - [ 'clientdb', 'employeedb', 'providerdb' ]

# 同with_items一样, 也可以使用定义好的变量
  with_nested:
    - "{{ users }}"
    - [ 'clientdb', 'employeedb', 'providerdb' ]
```

## 遍历字典
- with_dict
```
# 变量文件
---
users:
  alice:
    name: Alice Appleworth
    telephone: 123-456-7890
  bob:
    name: Bob Bananarama
    telephone: 987-654-3210

# 遍历字典
tasks:
  - name: Print phone records
    debug:
      msg: "User {{ item.key }} is {{ item.value.name }} ({{ item.value.telephone }})"
    with_dict: "{{ users }}"
```

## 遍历文件
- with_file
```
---
- hosts: all

  tasks:

    - debug:
        # item为每个文件的内容
        msg: "{{ item }}"
      with_file:
        - first_example_file
        - second_example_file
```

## Looping over Fileglobs
- with_fileglob匹配单个目录中的所有文件(不递归, 匹配一个表达式)
- 如果在with_fileglob中使用相对路径, base为roles/rolename/files目录
```
---
- hosts: all

  tasks:

    # 1. 确保目标目录存在
    - name: Ensure target directory exists
      file:
        dest: "/etc/fooapp"
        state: directory

    # 2. 拷贝匹配到的文件
    - name: Copy each file over that matches the given pattern
      copy:
        src: "{{ item }}"
        dest: "/etc/fooapp/"
        owner: "root"
        mode: 0600
      with_fileglob:
        - "/playbooks/files/fooapp/*"
```

## 循环并行数据集
- with_together
- 这个功能并不常用
```
# 假设有如下数据
---
alpha: [ 'a', 'b', 'c', 'd' ]
numbers:  [ 1, 2, 3, 4 ]

# 结合数据
tasks:
  - debug:
      msg: "{{ item.0 }} and {{ item.1 }}"
    with_together:
      - "{{ alpha }}"
      - "{{ numbers }}"
```

## 遍历子元素
- with_subelements
- 假设你要创建一些用户, 然后允许他们通过一些ssh密钥登陆
```
# vars_files
---
users:
  - name: alice
    authorized:
      - /tmp/alice/onekey.pub
      - /tmp/alice/twokey.pub
    mysql:
        password: mysql-password
        hosts:
          - "%"
          - "127.0.0.1"
          - "::1"
          - "localhost"
        privs:
          - "*.*:SELECT"
          - "DB1.*:ALL"
  - name: bob
    authorized:
      - /tmp/bob/id_rsa.pub
    mysql:
        password: other-mysql-password
        hosts:
          - "db1"
        privs:
          - "*.*:SELECT"
          - "DB2.*:ALL"

# 使用变量
- name: Create User
  user:
    name: "{{ item.name }}"
    state: present
    generate_ssh_key: yes
  with_items:
    - "{{ users }}"

- name: Set authorized ssh key
  authorized_key:
    user: "{{ item.0.name }}"
    key: "{{ lookup('file', item.1) }}"
  with_subelements:
     - "{{ users }}"
     - authorized

- name: Setup MySQL users
  mysql_user:
    name: "{{ item.0.name }}"
    password: "{{ item.0.mysql.password }}"
    host: "{{ item.1 }}"
    priv: "{{ item.0.mysql.privs | join('/') }}"
  with_subelements:
    - "{{ users }}"
    - "{{ mysql.hosts }}"
```
Subelements walks a list of hashes (aka dictionaries) and then traverses a list with a given (nested sub-)key inside of those records.

Optionally, you can add a third element to the subelements list, that holds a dictionary of flags. Currently you can add the 'skip_missing' flag. If set to True, the lookup plugin will skip the lists items that do not contain the given subkey. Without this flag, or if that flag is set to False, the plugin will yield an error and complain about the missing subkey.

The authorized_key pattern is exactly where it comes up most.

## 遍历整数序列
- with_sequence产生一组序列元素, 可以指定起始值, 结束值, 可选的间隔, 可选的字符串格式 
```
---
- hosts: all

  tasks:

    # 创建组
    - group:
        name: "evens"
        state: present
    - group:
        name: "odds"
        state: present

    # 创建一些用户
    - user:
        name: "{{ item }}"
        state: present
        groups: "evens"
      with_sequence: start=0 end=32 format=testuser%02x

    # 创建一些偶数名目录
    - file:
        dest: "/var/stuff/{{ item }}"
        state: directory
      with_sequence: start=4 end=16 stride=2

    # 一个序列插件的简单用法
    # 创建四个组
    - group:
        name: "group{{ item }}"
        state: present
      with_sequence: count=4
```

## 随机选择
- with_random_choice随机选取一些值
- 可以作为简易版的负载均衡(有特定的负载均衡模块)
```
- debug:
    msg: "{{ item }}"
  with_random_choice:
     - "go through the door"
     - "drink from the goblet"
     - "press the red button"
     - "do nothing"
```

## Do-Until循环
- 有时需要一直做一个任务直到满足特定条件
```
# 尝试5次, 间隔10秒
- shell: /usr/bin/foo
  register: result
  until: result.stdout.find("all systems go") != -1
  retries: 5
  delay: 10
```

## 查找第一个匹配的文件
- 不常用的功能
- 这并不是一个通常意义上的循环
```
# 如果你想引用一个文件, 而该文件是从一组文件中根据给定条件匹配出来的 这组文件中部分文件名由变量拼接而成 针对该场景你可以这样做
- name: INTERFACES | Create Ansible header for /etc/network/interfaces
  template:
    src: "{{ item }}"
    dest: "/etc/foo.conf"
  with_first_found:
    - "{{ ansible_virtualization_type }}_foo.conf"
    - "default_foo.conf"

# 该功能还有一个更完整的版本, 可以配置搜索路径
- name: some configuration template
  template:
    src: "{{ item }}"
    dest: "/etc/file.cfg"
    mode: 0444
    owner: "root"
    group: "root"
  with_first_found:
    - files:
       - "{{ inventory_hostname }}/etc/file.cfg"
      paths:
       - ../../../templates.overwrites
       - ../../../templates
    - files:
        - etc/file.cfg
      paths:
        - templates
```

## 遍历程序执行的结果
- 不常用的功能
```
- name: Example of looping over a command result
  shell: "/usr/bin/frobnicate {{ item }}"
  with_lines:
    - "/usr/bin/frobnications_per_host --param {{ inventory_hostname }}"
```
 
## 遍历带索引的列表
```
- name: indexed loop demo
  debug:
    msg: "at array position {{ item.0 }} there is a value {{ item.1 }}"
  with_indexed_items:
    - "{{ some_list }}"
```

## 遍历ini文件
- ini插件
```
# ini文件
[section1]
value1=section1/value1
value2=section1/value2

[section2]
value1=section2/value1
value2=section2/value2

# 使用with_ini
- debug:
    msg: "{{ item }}"
  with_ini:
    - value[1-2]
    - section: section1
    - file: "lookup.ini"
    - re: true
```

## 循环使用register
- 当对处于循环中的某个数据结构使用register来注册变量时, 结果包含一个results属性, 这是从模块中得到的所有响应的一个列表
```
- shell: "echo {{ item }}"
  with_items:
    - "one"
    - "two"
  register: echo

# 检查结果
- name: Fail if return code is not 0
  fail:
    msg: "The command ({{ item.cmd }}) did not have a 0 return code"
  when: item.rc != 0
  with_items: "{{ echo.results }}"
```

## 遍历库
- 如果要遍历库, 有多种方法, 一个是使用with_items加上play_hosts, 或者使用groups
- 使用inventory_hostnames插件
```
# 显示库中的所有host
- debug:
    msg: "{{ item }}"
  with_items:
    - "{{ groups['all'] }}"

# 显示当前play的所有host
- debug:
    msg: "{{ item }}"
  with_items:
    - "{{ play_hosts }}"

# 使用inventory_hostnames
# 显示库中所有host
- debug:
    msg: "{{ item }}"
  with_inventory_hostnames:
    - all

# 显示符合表达式的所有主机
# eg. 除了www组的所有主机
- debug:
    msg: "{{ item }}"
  with_inventory_hostnames:
    - all:!www
```

## 循环控制
- 同时使用with_loops和task include
- ansible自动设置item变量, 会导致嵌套的循环变量被覆盖
- 使用loop_control指定循环使用的变量名
```
# main.yml
- include: inner.yml
  with_items:
    - 1
    - 2
    - 3
  loop_control:
    loop_var: outer_item

# inner.yml
- debug:
    msg: "outer item={{ outer_item }} inner item={{ item }}"
  with_items:
    - a
    - b
    - c

# label标签
- name: create servers
  digital_ocean:
    name: "{{ item.name }}"
    state: present
  with_items:
    - name: server1
      disks: 3gb
      ram: 15Gb
      network:
        nic01: 100Gb
        nic02: 10Gb
        ...
  loop_control:
    label: "{{item.name}}"

# pause标签, 可以指定循环间隔
# main.yml
- name: create servers, pause 3s before creating next
  digital_ocean:
    name: "{{ item }}"
    state: present
  with_items:
    - server1
    - server2
  loop_control:
    pause: 3
```