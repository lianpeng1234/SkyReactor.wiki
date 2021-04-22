# 概念
同步：进程获取数据时，数据需要从内核态复制到用户态

异步：进程获取数据时，操作系统已经提前将数据从内核态复制到用户态

阻塞：进程是阻塞的，例如 你去买包子，但是包子还没有出锅，你只能买完包子才能干其它的事情

非阻塞：进程是非阻塞的，例如 你去买包子，但是包子还没有出锅，你可以先去买豆浆，然后再买包子，如果包子还没有出锅，你可以再去买油条，然后再回来买包子

# 操作系统五种IO模型
阻塞式IO：阻塞，同步

非阻塞式IO：非阻塞，同步，需进程自行实现轮询机制

IO多路复用：非阻塞、同步。与阻塞式IO相比操作系统替进程实现了轮询机制（select，poll，epoll）

信号驱动式IO：非阻塞、同步。进程在操作系统层面注册信号(信号可以理解为事件，例如 socket 的 accept事件，read事件)通知函数。当进程关心的信号被触发时，执行系统调用获取数据（同步）。与IO多路复用相比，不再需要轮询机制

异步IO：非阻塞、异步。进程在操作系统层面注册信号(信号可以理解为事件，例如 socket 的 accept事件，read事件)和callback函数。当进程关心的信号被触发时，获取数据（此时数据已经从内核态复制到了用户态）执行业务逻辑。

java bio 属于阻塞式IO

java nio 属于IO多路复用

# Reactor模型
建立在 java nio 之上的，java nio是建立在IO多路复用之上的

## 单reactor单线程
* socket accpet事件，read事件公用一个 selector
* 业务处理是单线程

## 单reactor多线程
* socket accpet事件，read事件公用一个 selector
* 业务处理是多线程

## 主从reactor多线程
* master reactor 监听 accept 事件，slave reactor 监听 read 事件
* master 与 slave 不通用 selector
* 业务处理是多线程

## 一主多从reactor多线程
* master reactor 监听 accept 事件，多个 slave reactor 监听 read 事件
* master 与 slave 不公用 selector
* slave 之间不公用 selector
* 业务处理是多线程


