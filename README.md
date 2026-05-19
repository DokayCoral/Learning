# Learning
对于人来说，一个工具，重要的是：”它是什么，用什么样的方法解决了什么样的问题“。

学习git项目的最简单的步骤：1. 下载工具项目；2. 使用项目；3. 阅读项目源码，了解”它是什么，用什么样的方法解决了什么样的问题“；

Claude Code可以帮我们实现这些过程的加速。1. 给定git项目链接，下载git项目，同时为项目配备各种配件；2. 这一步属于辅助学习的过程，不在这里做详细描述；3. 最复杂的部分。下面单独开一节说明。

如何让AI确定一个项目：”它是什么，用什么样的方法解决了什么样的问题“。

以下几方面是我们学习的素材：1. 代码源码；2. 项目自己的docs和readme；3. 互联网上的参考资料；

那么我们可以编辑这样的流程：1. 收集互联网上的参考资料；2. 阅读项目docs和readme；3. 针对1、2步中的内容，列出Q-A文档，把每项Q-A代入源码中验证，验证通过的保留，反之删除；4. 整体阅读源码，补充没有涉及的重点。 

另外还需要产出的：项目没有解决什么问题，项目还可能存在什么问题。



如何配置文件夹和工具使得claude code规范地运行起来？配置哪些工具让claude code规范地运行起来？

## 如何配置文件夹和工具使得CC规范地运行起来？

我们参考CC的官方文件。“**Extending the base capabilities:** The built-in tools are the foundation. You can extend what Claude knows with [skills](https://code.claude.com/docs/en/skills), connect to external services with [MCP](https://code.claude.com/docs/en/mcp), automate workflows with [hooks](https://code.claude.com/docs/en/hooks), and offload tasks to [subagents](https://code.claude.com/docs/en/sub-agents). These extensions form a layer on top of the core agentic loop. See [Extend Claude Code](https://code.claude.com/docs/en/features-overview) for guidance on choosing the right extension for your needs.”

根据文档，应该是一个“6+3”的组织形式。我们下载CC源码验证。两个settings.json确定可以自动加载。直接查看源码太费token，我们可以看看有没有现成的指令可以观察上下文内容，通过观察上下文内容来确定这些内容是否被预加载。
