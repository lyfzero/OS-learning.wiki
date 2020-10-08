Welcome to the OS-rcore-learning wiki!
# 20200920

## rust学习：

学习内容：
- Rust程序设计语言1-11章
- Rust编程之道第二、三章

已完成：
1. 变量、语句、表达式、函数、控制流、模块等基础概念
2. 基本、复合数据类型、集合类型、枚举，类型系统
2. 所有权

待做：
1. 继续学习《Rust编程之道》
2. 多关注Rust社区
3. 练习Rust编程题

##

笔记链接：
- https://shimo.im/docs/Jwjw69Vykk9CcPWj/ 《rust程序设计语言》，可复制链接后用石墨文档 App 或小程序打开
- https://shimo.im/docs/YdCyqprWtVVP8dYY/ 《rust编程之道笔记》，可复制链接后用石墨文档 App 或小程序打开

## OS
学习内容：
- 学堂在线RISC-V课程
- rCore lab

已完成：
- RISC-V：概述、中断
- 实验环境搭建、lab0

待做：
- 继续学习RISC-V
- lab1（及后续lab，整理实验记录和总结）

## 总结
刚开始学习OS和rust，rust感觉上是融合了很多种语言的特性，发展出它独有的特别注重安全性和健壮性的各种规范，看起来发展前景应该会很不错，不过学习门槛开始曲线可能较陡，需要进一步强化理解。RISC-V刚学了一些比较基础性的内容。

# 20200924
## Rust学习

学习内容：
- Rust程序设计语言
- Rustlings编程练习
- 《Rust编程之道》

已完成：
- Rustlings题集大部分内容（除threads、conversions、generics、iterators）
- Rust程序设计语言：错误处理、泛型、trait、测试、模块、智能指针

待做：
- Rust程序设计语言：并发、面向对象、模式匹配
- 《Rust编程之道》所有权系统、结构化编程
- Rustlings题集剩余内容
- Learn Rust the Hard Way 编程练习15道+
- leetcode练习（Rust）
## 总结
Rust的trait、错误处理、所有权系统等非常重要，还需进一步掌握。
（前几天课程任务较多，学习时间较为零散，忘了记录下来。）

# 20200926
## Rust学习
学习内容：
- Rust程序设计语言
- Rustlings编程练习
- 《Rust编程之道》
- learn rust the hard way编程练习

已完成：
- Rust程序设计语言：大部分已看完
- Rustlings已做完
- Learn Rust the Hard Way 编程练习10道

待完成：
- Learn Rust the Hard Way编程练习
- Leetcode题目Rust语言编写10道 

# 20200930

这几天复习考试，时间比较紧张，没有做太多相关内容。明天开始抓紧点。

# 20201005

linux系统更新的时候崩了，在重装系统。然而引导遇到了很多问题……
该踩的坑还是得一个一个踩出来啊。
任重而道远。

# 20201006

## task1:配置环境

今天花了很长时间重装了系统，主要麻烦在引导问题（win10通过manjaro引导的）。从manjaro换到了ubuntu，暂时可以用了，只不过目前引导还没有完全配置好，开机需要一系列的grub rescue（哭）。
将ubuntu基本配置好后，把rCore需要的实验环境重新装了一遍。QEMU模拟的RISC-V64运行成功，接下来做lab0。

## task2：重做lab0

跟着 lab0 的实验指导重新做了一遍，整理了其中遇到的一些操作系统、Rust、RISC-V相关的知识点和在实验中遇到的一些小问题。
![runwell](https://raw.githubusercontent.com/lyfzero/OS-learning/master/rCore-labs/notes/imgs/lab0_notes_runwell.png)
## 本周安排（-10.12)：

学习lab1-4相关内容并做完实验。

# 20201007

## task1: lab1

复习了操作系统有关中断的知识点，跟着 lab1 的实验指导做了一遍，完成了实验一的题目。笔记和试验记录在 notes 中。

## task2：RISC-V

做实验的时候发现 RISC-V 指令不是很熟悉，看了一下相关的内容（主要是熟悉指令和寄存器等）

# 20201008

## 计划

在做 lab2 的时候发现很多东西掌握的不是很好，整理了一下需要学习和巩固的知识点及相关资料：之后将所有笔记和实验报告记录在notes目录下

前期（因为各种原因）做的 report 不是很详细，接下来按照下面的格式记录每日的计划（及相关资源）、任务完成度（学习内容+笔记）、总结，做好复盘，加油！

## task1：OS内存管理

大致看了 lab2 和 lab3 实验指导，这两个实验是物理内存和虚拟内存相关内容。为了补充和巩固相关知识，看了b站上的清华操作系统慕课第3-6章内存部分，及《现代操作系统》的第三章内存管理。

整理的笔记：[](待链接)。 

# 20201009

## 计划
- 完成lab2
- 看 RISC-V 指令和寄存器
- 按 Rust 待巩固知识点顺序复习，做编程题
