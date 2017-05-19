# 策略 
- 2.0以后加入了一个控制play执行的新方法, 默认play使用linear策略执行
- 所有主机按顺序从上到下按顺序执行, 5个并发
- ansible自带的第二个策略是free, 允许自由执行
```
- hosts: all
  strategy: free
  tasks:
  ...
```

# 策略插件
- 策略通过新类型的插件实现, 这意味着以后新的执行策略可以被引入
- eg. [debug](http://docs.ansible.com/ansible/playbooks_debugger.html)