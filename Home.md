# 博客后端 Wiki

`blog` 是 Spring Boot 模块化单体，负责文章、评论、账号、社交、附件和站点管理。开发时，浏览器经前端 Vite 代理调用后端。部署时，Nginx 将 API 和 WebSocket 请求转给后端，从 MinIO 提供前端静态资源。

| 任务 | 文档 |
| --- | --- |
| 第一次启动后端，与前端联调 | [本地开发](https://github.com/Zer0Drv/blog/wiki/%E5%90%8E%E7%AB%AF%E6%9C%AC%E5%9C%B0%E5%BC%80%E5%8F%91) |
| 定位业务模块，修改接口或数据库 | [架构与接口](https://github.com/Zer0Drv/blog/wiki/%E5%90%8E%E7%AB%AF%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8E%A5%E5%8F%A3) |
| 选择测试、排查故障、发布或回滚 | [测试与运维](https://github.com/Zer0Drv/blog/wiki/%E5%90%8E%E7%AB%AF%E6%B5%8B%E8%AF%95%E4%B8%8E%E8%BF%90%E7%BB%B4) |

新功能按仓库的 Issue、分支、PR 流程推进。跨仓需求在两侧记录接口兼容性和发布顺序。[贡献流程](https://github.com/Zer0Drv/blog/blob/main/CONTRIBUTING.md) · [需求基线](https://github.com/Zer0Drv/blog/blob/main/docs/requirements-v1.md) · [前端 Wiki](https://github.com/Zer0Drv/blog-ui/wiki)
