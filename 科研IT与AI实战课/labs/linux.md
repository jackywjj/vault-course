# 任务记录与 Linux 日志

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

[SSH 与文件查看](../03-linux/08-ssh.md)先读任务表，再查各任务的运行日志。`snapshot.txt` 记录故障发生时的状态。两份汇总表的差别可以帮助判断写入是否完成。

## 配套文件

### `data/tasks.csv`

~~~~csv
task_id,status
R06,failed
R07,done
~~~~

### `linux/count.py`

~~~~python
"""用约一分钟观察 tmux 会话中的进程。只向终端输出。"""

import os
import time

print(f"demo07 pid={os.getpid()} status=running", flush=True)
try:
    for step in range(1, 61):
        time.sleep(1)
        print(step, flush=True)
except KeyboardInterrupt:
    print("demo07 status=interrupted")
    raise SystemExit(130) from None
print("demo07 status=done")
~~~~

### `linux/runs/R06/run.txt`

~~~~text
R06 21:08 input=tasks.csv rows=2
R06 21:09 writing linux/runs/R06/summary.csv
R06 21:09 OSError: [Errno 28] No space left on device
~~~~

### `linux/runs/R06/snapshot.txt`

~~~~text
R06 21:09 simulated
output_dir=linux/runs/R06
disk_avail=0 B
memory_available=6 GiB
~~~~

### `linux/runs/R06/summary.csv`

~~~~csv
status,count
~~~~

### `linux/runs/R07/run.txt`

~~~~text
R07 21:18 input=tasks.csv rows=2
R07 21:19 wrote linux/runs/R07/summary.csv
R07 input=tasks.csv rows=2 status=done
~~~~

### `linux/runs/R07/summary.csv`

~~~~csv
status,count
failed,1
done,1
~~~~
