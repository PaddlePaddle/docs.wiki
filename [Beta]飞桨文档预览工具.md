# [Beta]飞桨文档预览工具

## 一、说明

当修改了 [PaddlePaddle/Paddle](https://github.com/PaddlePaddle/Paddle) 或 [PaddlePaddle/docs](https://github.com/PaddlePaddle/docs) 中关于飞桨文档的内容后，你需要检查修改后的格式是否正确无误，因此需要观察你修改PR的官网预览效果。


## 二、Docs 的预览

当你提交PR后，bot会自动发送该PR的预览链接，如下：

![image](https://user-images.githubusercontent.com/11935832/164955484-9b1d0b5e-50ef-4e3a-a8ea-86bcfeee6d24.png)

只需要等 Docs-New 的CI运行完成后（注意，目前要能运行至只差 `approve` 的状态，才能正常预览，否则可能会 Oops），就可以正常预览了。

### 三、通过 Docs ，一起构建 Paddle 的预览

你可以在 Docs PR 的描述区，通过关键词 `PADDLEPADDLE_PR=xxx` 同时构建Docs 与 Paddle 两个PR的预览，即中英文文档预览（xxx 为 Paddle 的PR号，如 `PADDLEPADDLE_PR=40926`）。

![image](https://user-images.githubusercontent.com/11935832/160040388-30c7bf53-cd80-4101-94b7-6cd57bc1709d.png)


Note：使用此方法，需要等 Paddle PR 的 `PR-CI-Build` 流水线通过后，才会正确的构建 Paddle 的预览。

### 四、Paddle 的预览(支持)
你可以在 Paddle PR 的描述区，提交PR并在commit 阶段，加上 关键词 `test=docs_preview` 同时构建 Paddle PR的预览，即英文文档预览（xxx 为 Paddle 的PR号）。
![image](https://user-images.githubusercontent.com/79295425/206376276-4653823f-d476-4ef8-b1b1-75129bff94f6.png)


Note：使用此方法，需要等 Paddle PR 的 `PR-CI-Build` 流水线通过后，才会正确的构建 Paddle 的预览。
并由paddle-bot触发回复：

![image](https://user-images.githubusercontent.com/79295425/206376779-478b7e56-0871-4968-a300-a78d1d318b27.png)

