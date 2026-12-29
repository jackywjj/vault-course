# 11　Python 的类与对象

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P21–P22　·　3 分钟

把一次计算任务写成对象时，先区分两件事。对象保存哪些信息？哪些操作需要读取这些信息？

`Task` 定义任务的共同结构。每个实例保存自己的编号 `task_id` 和状态 `status`。调用 `label()` 时，`self` 指向当前实例，因此不同对象会生成各自的标签。

## 观察实例状态

在本机提取出的 `debian13-lab` 目录运行下面的命令。在教学机上使用 `worker`，先进入 `/workdisk/debian13-lab`。

```bash
cat web/task.py
python3 web/task.py
```

读[类定义](../labs/web.md)时，找到初始化方法、实例属性和返回标签的方法。修改内存中的属性不会自动写回数据库，持久化需要应用显式保存。

## 注意事项

- **创建对象时报参数错误**　按构造方法的顺序传入任务编号和状态，省去 self。
- **读取属性时报错**　核对初始化时是否给 self.task_id 和 self.status 赋值。
- **打印出方法信息**　检查调用时有没有加括号，使用 task.label() 取得标签。
- **改了状态却查不到变化**　实例属性只在内存中更新，写回数据库需另行保存。

## 课堂自查

运行 python3 web/task.py，对照 task 对象的属性检查 label() 返回的内容。

**核对结果**　task_id 为 R07，status 为 done，程序输出 R07 done。

## AI 提示词

> 用 Python 定义 Task 类，保存 task_id 和 status。创建 R07 实例，调用 label() 返回以空格分隔的编号和状态。

## 参考资料

- [Python 官方教程，类、对象和方法](https://docs.python.org/zh-cn/3/tutorial/classes.html)

---

[上一节](../03-linux/10-storage.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/12-routing.md)
