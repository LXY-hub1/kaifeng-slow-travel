# 开封慢游

开封市旅游行程规划网页。选择日期、天数和兴趣，即可生成含每日安排、景点地图和费用预估的行程，并导出 PNG 攻略。

## 本地运行

1. 安装 Docker Desktop。首次运行先将 [环境变量模板](.env.example) 复制为 `.env`。
2. 按模板填写兼容 OpenAI 的模型接口、高德 Web 服务 Key、Web 端 JS API Key 和安全密钥，以及小红书网页登录 Cookie。
3. 在项目根目录执行 `docker compose up -d --build`，打开 <http://localhost:7860>。

- 首页 `/` 可直接开始规划，或选择一日、两日和三日快捷方案。
- 规划页 `/plan` 可调整日期、天数、兴趣及更多偏好。
- 历史行程页 `/history` 可重新打开已生成的开封攻略。
- `/health` 查看服务健康状态，`/docs` 查看 API 文档。

修改配置后执行 `docker compose up -d --force-recreate`。行程保存在 Compose 数据卷中。

龙亭实景照片由 Zhangmoon618 拍摄，收录于 [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dragon_Pavilion_2.jpg)。
