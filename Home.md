
<img width="641" height="327" alt="image" src="https://github.com/user-attachments/assets/86a6ea73-4949-4f87-8e58-8ed376b61c13" />
<img width="554" height="372" alt="image" src="https://github.com/user-attachments/assets/0a5617a7-c1f8-437c-abf4-1b437d88f201" />

用户进程访问物理内存流程，主要分四个步骤：
1.	CPU 读取用户进程要访问内存的逻辑地址。
2.	CPU向MMU发请求，获取地址对应的物理地址。
3.	MMU查询逻辑地址对应的物理地址
1)	查询TLB，命中，返回物理地址给CPU
2)	TLB未命中，TWU 根据配置的页表的物理地址，访问进程的页表。
3)	TWU查询进程页表时，先从Cache里查询页表项，命中，更新到TLB，
返回给CPU物理地址。
4)	Cache 未命中时，从内存页表中获取对应页表项更新到Cache。
5)	MMU从Cache中获取页表项，检查页表项对应的物理页框是否已分配。
6)	未分配物理页框，触发缺页中断，kernel响应中断，中断程序处理页表项
对应的物理页框分配。
7)	内存不足，将硬盘的进程映像swap到物理页框，即将逻辑地址映射到硬盘区域。
8)	将新建立的页表项更新用户进程页表。
4.	CPU从MMU获取到物理地址，对相应的物理进行读写操作。



