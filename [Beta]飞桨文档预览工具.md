# [Beta]飞桨文档预览工具

## 一、说明

当修改了 [PaddlePaddle/Paddle](https://github.com/PaddlePaddle/Paddle) 或 [PaddlePaddle/docs](https://github.com/PaddlePaddle/docs) 中关于飞桨文档的内容后，你需要检查修改后的格式是否正确无误，因此需要观察你修改PR的官网预览效果。


## 二、Docs 的预览

### 1、点击 Docs-NEW 的 Details 进入日志页面。
当你提交PR后，Docs-NEW 流水线一方面会进行文档的格式检查以及示例代码检查，另一方面会构建预览，在该流水线运行完成后（无论状态是成功✅ 或是失败❌），都可以点击 Details，
进入日志详情。

![image](https://user-images.githubusercontent.com/11935832/160039052-4ce7404c-dbc6-430b-a68d-21c8d49b73b0.png)

### 2、找到预览链接并打开

通过关键词 `ipipe_log_param_preview_url` 找到预览链接，并打开，会进入你的PR构建的官网预览，然后进入你修改的文档，即可查看预览效果。

![image](https://user-images.githubusercontent.com/11935832/160039724-bd3ea2fc-10bb-4d7e-8d1f-54193eaae3a3.png)

Note：如果构建失败，可以点击日志页面右上角的 **重新构建** 构建预览。

![image](https://user-images.githubusercontent.com/11935832/160040464-1a0fa38a-bac2-4701-863f-921d2be53aaf.png)


### 三、通过 Docs ，一起构建 Paddle 的预览

你可以在 Docs PR 的描述区，通过关键词 `PADDLEPADDLE_PR=xxx` 同时构建Docs 与 Paddle 两个PR的预览，即中英文文档预览（xxx 为 Paddle 的PR号，如 `PADDLEPADDLE_PR=40926`）。

![image](https://user-images.githubusercontent.com/11935832/160040388-30c7bf53-cd80-4101-94b7-6cd57bc1709d.png)


Note：使用此方法，需要等 Paddle PR 的 `PR-CI-Build` 流水线通过后，才会正确的构建 Paddle 的预览。

### 四、Paddle 的预览(暂未支持)