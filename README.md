# pairwise-ticket-assign-transfer

## 领域

应用开发

## 主题

客服工单分配与转接

## 说明

分配按在线、转接按唯一、超时按升级。

## 目录

- `fullstack/__init__.py`
- `fullstack/ticket.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_ticket.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
