# 条件
- 根据条件控制执行

## when语句
```
tasks:
  - name: "shut down Debian flavored systems"
    command: /sbin/shutdown -t now
    when: ansible_os_family == "Debian"

# 组合条件
tasks:
  - name: "shut down CentOS 6 and Debian 7 systems"
    command: /sbin/shutdown -t now
    when: (ansible_distribution == "CentOS" and ansible_distribution_major_version == "6") or
          (ansible_distribution == "Debian" and ansible_distribution_major_version == "7")

# 列表形式的条件, and逻辑
tasks:
  - name: "shut down CentOS 6 systems"
    command: /sbin/shutdown -t now
    when:
      - ansible_distribution == "CentOS"
      - ansible_distribution_major_version == "6"

# 根据运行结果选择做些什么
tasks:
  - command: /bin/false
    register: result
    ignore_errors: True

  - command: /bin/something
    when: result|failed

  - command: /bin/something_else
    when: result|succeeded

  - command: /bin/still/something_else
    when: result|skipped
```
- 查看系统支持哪些事件
```
ansible hostname.example.com -m setup
```
- 将string转化为int
```
tasks:
  - shell: echo "only on Red Hat 6, derivatives, and later"
    when: ansible_os_family == "RedHat" and ansible_lsb.major_release|int >= 6
```
- 也可以使用定义的变量
```
# 定义变量
vars:
  epic: true

# 使用
tasks:
  - shell: echo "This certainly is epic!"
    when: epic

tasks:
  - shell: echo "This certainly isn't epic!"
    when: not epic
```
- 判断变量是否定义
```
tasks:
  - shell: echo "I've got '{{ foo }}' and am not afraid to use it!"
    when: foo is defined

  - fail: msg="Bailing out. this play requires 'bar'"
    when: bar is undefined
```

## 循环和条件
- when语句对每个元素都进行判断
```
tasks:
  - command: echo {{ item }}
    with_items: [ 0, 2, 4, 6, 8, 10 ]
    when: item > 5
```
- 使用default过滤器提供一个空的iterator, 根据定义好的循环变量跳过整个task
```
# 列表
- command: echo {{ item }}
  with_items: "{{ mylist|default([]) }}"
  when: item > 5

# 字典
- command: echo {{ item.key }}
  with_dict: "{{ mydict|default([]) }}"
  when: item.value > 5
```

## 加载自定义facts
```
tasks:
  - name: gather site specific fact data
    action: site_facts
  - command: /usr/bin/thingy
    when: my_custom_fact_just_retrieved_from_the_remote_system == '1234'
```

## 在roles和includes中使用when
- 如果有多个tasks使用相同的条件语句, 可以将条件加到include中
```
# include
- include: tasks/sometasks.yml
  when: "'reticulating splines' in output"

# role
- hosts: webservers
  roles:
    - { role: debian_stock_config, when: ansible_os_family == "Debian" }
```

## Conditional Imports
- 有时需要在一个playbook中根据特定的情景做特定的事, 比如在一个playbook中操作不同的平台和系统版本
```
---
# for vars/CentOS.yml
apache: httpd
somethingelse: 42

---
- hosts: all
  remote_user: root
  vars_files:
    - "vars/common.yml"
    - [ "vars/{{ ansible_os_family }}.yml", "vars/os_defaults.yml" ]
  tasks:
  - name: make sure apache is started
    service: name={{ apache }} state=started

# 需要在事先安装facter或ohai
# for facter
ansible -m yum -a "pkg=facter state=present"
ansible -m yum -a "pkg=ruby-json state=present"

# for ohai
ansible -m yum -a "pkg=ohai state=present"
```

## 根据变量选择文件和模板
```
- name: template a file
  template: src={{ item }} dest=/etc/myapp/foo.conf
  with_first_found:
    - files:
       - {{ ansible_distribution }}.conf
       - default.conf
      paths:
       - search_location_one/somedir/
       - /opt/other_location/somedir/
```

## 注册变量
```
- name: test play
  hosts: all

  tasks:
    - shell: cat /etc/motd
      register: motd_contents

    - shell: echo "motd contains the word hi"
      when: motd_contents.stdout.find('hi') != -1

# 使用变量访问文件/模板
- name: registered variable usage as a with_items list
  hosts: all
  tasks:
    - name: retrieve the list of home directories
      command: ls /home
      register: home_dirs

    - name: add home dirs to the backup spooler
      file: path=/mnt/bkspool/{{ item }} src=/home/{{ item }} state=link
      with_items: "{{ home_dirs.stdout_lines }}"
      # same as with_items: "{{ home_dirs.stdout.split() }}"

# 检查注册变量是否为空
- name: check registered variable for emptiness
  hosts: all
  tasks:
    - name: list contents of directory
      command: ls mydir
      register: contents

    - name: check contents for emptiness
      debug: msg="Directory is empty"
      when: contents.stdout == ""
```






