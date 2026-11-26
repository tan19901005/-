# 当前项目状态与核对记录

2026-11-26：暂缓正式发布，云端后端及豆包服务暂不对外开放。历史 Android 演示由作者确认；本轮未运行安装包。游客入口见 frontend/lib/screens/login_screen.dart，不代表全部功能离线可用。公开源码展示当前开发成果，不代表最终产品；未来迭代和发布以作者实际决定为准。

## 实现与验证边界

- 前端本地计算与陪伴：offline_calculator.dart、proactive_companion.dart 等存在实现，本轮未作真机验收。
- 通知记账：notification_accounting.dart 的监听插件接入为注释；不能宣称自动监听已打通。
- Java 鉴权：SecurityConfig.java 与 JwtUtil.java 有 JWT / BCrypt 代码；未作全栈认证测试。
- Python 安全：backend/app/security 下有 WAF 和链接过滤实现，规则不是完整安全保证。
- 本地加密：仅确认 encrypt 依赖，未发现 AES-GCM、Keystore / Keychain 的完整实现；不作为已验证能力。
- Redis：有配置，未找到 README 所列令牌桶限额的完整实现。
- 网络：api_service.dart 含 HTTP 配置，未实现已验证的强制 HTTPS；未访问该地址。
- 跨端：Flutter 技术基础不等于 Android、iOS、Web 均已测试或发布。

## 配置与公开材料

Java 数据库密码、JWT 密钥改用必填环境变量 MYSQL_PASSWORD、JWT_SECRET，模型字段使用 ARK_API_KEY；需自行提供高熵 JWT 密钥。旧公开默认凭据如曾用于实际服务，应先轮换；本轮没有测试其有效性，也没有重写 Git 历史。Python 配置仍应在部署前独立审查。

公开树缺少 docker-compose.yml、DEPLOY.md、.env.example、COPYRIGHT_FILING.md、deploy/ 及独立 LICENSE；移除 README 中对应的现成部署承诺。保留原非商业许可方向，不改变权利归属，不公开私人申请材料。

以上为当前核对结果，不是确定的未来功能清单。身体周期内容不构成医学诊断，学习、身体和消费数据应谨慎处理。

Python settings.py 的 MYSQL_PASSWORD 和 SECRET_KEY 改为必填环境配置；ARK_API_KEY 默认清空。发现的模型凭据字面值有效性未知，如曾启用须撤销或轮换。

WAF 自检实测：10 项中 8 通过、2 失败（SQL 注入及其 URL 编码样例），尽管进程退出码为 0，结果不得记为全通过。
