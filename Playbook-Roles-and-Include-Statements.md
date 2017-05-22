# Playbook Roles and Include Statements
[官方文档](http://docs.ansible.com/ansible/playbooks_roles.html)

## 简介
- 尽管可以将playbook写成一个非常大的文件, 最终你还是会减小并组织文件
- include task允许你将配置策略分成较小的文件, include将task从其他文件中拉过来, 引文handlers也是task, 也可以被include引用
- playbook也可以使用include引用别的playbook文件的play
- ansible中的role建立在include files和将他们组织成清爽可复用的理念之上

## tasks和plays include对比
- task和play都使用include关键字, 根据使用的位置和上下文区别
- 如果在play内使用include, 只能include task或task列表
- 如果在最上层使用include, 只能include play
```
# this is a 'play' include
- include: intro_example.yml

- name: another play
  hosts: all
  tasks:
    - debug: msg=hello

    # this is a 'task' include
    - include: stuff.yml
```

## tasks include文件和鼓励复用
- 假设你想在play或playbook间复用一些task, 可以使用include files
```
---
# 被引用的include file
# possibly saved as tasks/foo.yml

- name: placeholder foo
  command: /bin/foo

- name: placeholder bar
  command: /bin/bar

# 引用
tasks:
  - include: tasks/foo.yml

# 在include时传递参数, 将变量传递给include files以后, include files中就可以使用了
# 以下是参数传递的几种方式
# 1.
tasks:
  - include: wordpress.yml wp_user=timmy

# 2.
tasks:
  - { include: wordpress.yml, wp_user: timmy, ssh_keys: [ 'keys/one.txt', 'keys/two.txt' ] }

# 3.
tasks:
  - include: wordpress.yml
    vars:
        wp_user: timmy
        ssh_keys:
          - keys/one.txt
          - keys/two.txt
```
- 在handlers中使用include
```
---
# 定义一个重启apache的handler文件
# this might be in a file like handlers/handlers.yml
- name: restart apache
  service: name=apache state=restarted

# 引用
handlers:
  - include: handlers/handlers.yml
```
- 使用include导入playbook文件, 让你可以定义一个由其他playbook组合而成的顶层playbook
```
- name: this is a play at the top level of a file
  hosts: all
  remote_user: root

  tasks:

  - name: say hi
    tags: foo
    shell: echo "hi..."

- include: load_balancers.yml
- include: webservers.yml
- include: dbservers.yml
```

## 动态/静态include对比
- 在ansible 2.0之后, task inlcude可以是动态的, 就是说直到play执行到task时, 该task才被评估
- 此更改允许在include语句中使用循环
```
- include: foo.yml param={{item}}
  with_items:
  - 1
  - 2
  - 3

# 引用时使用变量
- include: "{{inventory_hostname}}.yml"
```

## Roles
- 角色是基于已知文件结构自动加载某些vars_files, tasks和handlers
- 基于role对内容进行分组, 可以轻松地与其他用户共享roles
```
# eg. 项目结构
site.yml
webservers.yml
fooservers.yml
roles/
   common/
     files/
     templates/
     tasks/
     handlers/
     vars/
     defaults/
     meta/
   webservers/
     files/
     templates/
     tasks/
     handlers/
     vars/
     defaults/
     meta/

# playbook示例
---
- hosts: webservers
  roles:
     - common
     - webservers
```
- 如果roles/x/tasks/main.yml存在, 其中的tasks会被加入play
- 如果roles/x/handlers/main.yml存在, 其中的handlers会被加入play
- 如果roles/x/vars/main.yml存在, 其中的变量会被加入play
- 如果roles/x/defaults/main.yml存在, 其中的变量会被加入play
- 如果roles/x/meta/main.yml存在, 其中的role依赖会被加入role列表
- Any copy, script, template or include tasks (in the role) can reference files in roles/x/{files,templates,tasks}/ (dir depends on task) without having to path them relatively or absolutely
- 1.4以后可以指定搜索roles的路径roles_path
- 如果roles目录下有文件不存在, 这些文件将被忽略

- 带参数/条件的roles
```
---
# 参数
- hosts: webservers
  roles:
    - common
    - { role: foo_app_instance, dir: '/opt/a',  app_port: 5000 }
    - { role: foo_app_instance, dir: '/opt/b',  app_port: 5001 }

# role中的每个task都会根据条件执行
- hosts: webservers
  roles:
    - { role: some_role, when: "ansible_os_family == 'RedHat'" }
```
- 如果在playbook中同时使用roles, tasks, vars, handlers role的优先级最高, 将被首先执行
- 如过要定义一些在执行role前后执行的任务
```
---

- hosts: webservers

  pre_tasks:
    - shell: echo 'hello'

  roles:
    - { role: some_role }

  tasks:
    - shell: echo 'still busy'

  post_tasks:
    - shell: echo 'goodbye'
```

## Role默认变量
- 创建defaults/main.yml
- 这些变量在所有可用变量中拥有最低优先级, 会被其他地方定义的变量覆盖

## Role依赖
- role依赖允许你在使用role时再引用别的role
- 依赖在role目录中的meta/main.yml文件中, 包含roles和对应的参数
```
---
dependencies:
  - { role: common, some_parameter: 3 }
  - { role: apache, apache_port: 80 }
  - { role: postgres, dbname: blarg, other_parameter: 12 }

# 指定绝对路径
---
dependencies:
   - { role: '/path/to/common/roles/foo', x: 1 }
``` 

## roles中嵌入的模块和插件
- 高级功能[](http://docs.ansible.com/ansible/playbooks_roles.html#id11)
