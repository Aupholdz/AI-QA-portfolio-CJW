# 05 · 接口自动化框架设计（pytest + requests）

> 展示框架设计思路，不含真实域名与账号。

## 目录结构

```
api_test/
├── config/
│   └── settings.py          # 环境地址、鉴权 Header 名（不含密码）
├── common/
│   ├── base_api.py          # requests 封装：自动带 token、打日志、统一断言
│   └── logger.py
├── fixture/
│   └── auth.py              # 登录 fixture：session 级复用 token
├── data/
│   └── xxx.yaml             # 数据驱动
├── testcases/
│   ├── conftest.py
│   ├── test_home.py
│   └── test_message.py
├── pytest.ini
└── run.py                   # 一键运行 + Allure 报告
```

## 设计要点

### 1. 鉴权集中管理
- 登录只做一次（session 级 fixture）
- token 通过 Header 注入，用例无需重复处理
- 支持多角色：前台 token / 后台 token 分开

### 2. 统一断言
响应统一包装 `{code, message, data, success}`：
```python
def assert_ok(resp):
    assert resp.status_code == 200
    body = resp.json()
    assert body["success"] is True
    assert str(body["code"]) in ("200", "0")
    return body
```

### 3. 数据驱动
用例参数放 YAML，`@pytest.mark.parametrize` 驱动，新增场景只改数据不改代码。

### 4. 可观测
- 每个请求/响应打印日志
- Allure 报告按 feature/story 组织
- 失败时保留请求体与响应体

## 运行方式

```bash
pip install -r requirements.txt
pytest
# 或
python run.py
allure serve output/allure-results
```

## 适用场景

- 冒烟回归：核心接口每次发版必跑
- 链路验证：登录 → 查询 → 下单 → 校验
- 数据核对：接口返回 vs 数据库 vs 缓存
