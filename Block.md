# Blocks
- 在2.0加入了块block功能, 用来将tasks进行逻辑分组甚至用于play的错误处理
- 大多数可以应用于单个task的都可以用于block
- 这不意味着指令影响block本身, 而是由附带的task继承
```
# block中的三个task在满足when的条件后执行, 并且提升权限
  tasks:
    - block:
      - yum: name={{ item }} state=installed
        with_items:
          - httpd
          - memcached
      - template: src=templates/src.j2 dest=/etc/foo.conf
      - service: name=bar state=started enabled=True
    when: ansible_distribution == 'CentOS'
    become: true
    become_user: root
```

# 错误处理
- 有点类似于异常
```
# rescue在block中的tasks执行错误时运行
# always始终执行
tasks:
  - block:
    - debug: msg='i execute normally'
    - command: /bin/false
    - debug: msg='i never execute, cause ERROR!'
    rescue:
      - debug: msg='I caught an error'
      - command: /bin/false
      - debug: msg='I also never execute :-('
    always:
      - debug: msg="this always executes"
```

- 在错误出现后运行handlers
```
tasks:
  - block:
    - debug: msg='i execute normally'
      notify: run me even after an error
    - command: /bin/false
    rescue:
      - name: make sure all handlers run
        meta: flush_handlers
handlers:
  - name: run me even after an error
    debug: msg='this handler runs even on error'
```