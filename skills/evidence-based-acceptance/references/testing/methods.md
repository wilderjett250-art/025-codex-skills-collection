# 按需测试参考

## Testing playwright

先用具体用户角色和代表性输入写场景，再决定浏览器用例如何定位元素、等待就绪和断言结果。保留原有关键断言。用例失败时先区分产品行为错误、环境问题和用例已失效；调整断言或跳过需要说明原因和影响。

来源：[Playwright Test Agents](https://playwright.dev/docs/test-agents)。

## Testing tdd

从正常业务入口选一个可观察结果。先让新用例对所缺行为失败，再补一个最小增量并重跑它。为订单、库存、权限或重试加入确有风险的边界。优先断言公共接口和最终状态，内部重构后用例仍应能用。

来源：[Matt Pocock TDD](https://github.com/mattpocock/skills/blob/main/docs/engineering/tdd.md)。
