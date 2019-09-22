### [创建 pull request](https://opensource.guide/zh-cn/how-to-contribute/#创建-pull-request)

在下面的情形时，请你务必使用PR：

*   提交补丁 (例如，纠正拼写错误、损坏的链接、或者是其它较明显的错误）
*   开始一项别人请求的任务，或者是过去在 issue 中早就讨论过的

一个 PR 并不代表着工作已经完成。它通常是尽早的开启一个 PR，是为了其他人可以观看或者给作者反馈意见。只需要在子标题标记为”WIP”（正在进行中）。作者可以在后面添加很多评论。

如果说项目是托管在 GitHub 上的，以下是我们总结出的提交 RP 的建议：

*   **[Fork 代码仓库](https://guides.github.com/activities/forking/)** 并克隆到本地，在本地的仓库配置”上游”为远端仓库。这样你可以在提交你的 PR 时保持和”上游”同步，会减少很多解决冲突的时间。(更多关于同步的说明，请参考[这里](https://help.github.com/articles/syncing-a-fork/).)
*   **[创建一个分支](https://guides.github.com/introduction/flow/)** 用于自己编辑。
*   **参考任何相关的issue** 或者在你的 RP 中支持文档(比如. “Closes #37.”)
*   **包含之前和之后的快照** 如果你的改动是包含了不同的 HTML/CSS。在你的 PR 中拖拉相应的图片。
*   **测试你的改动！** 若测试用例存在的话，跑一遍，以覆盖你的更改，若没有的话，则创建相应的用例。无论测试是否存在，一定要确保你的改动不会破坏掉现有的项目。
*   **和项目现有的风格保持一致** 尽你最大的努力，这也就是意味着在使用缩进、分号、以及注释很可能和你自己的风格大相径庭，但是为了节省维护者的精力，以及未来他人更好的理解和维护，还请你容忍一下。

如果这是你第一次提交 PR。可以浏览 [PR 制造](http://makeapullrequest.com/)的文档，这是 [@kentcdodds](https://github.com/kentcdodds) 专门为初次创建 PR 的人写的公开的资料。