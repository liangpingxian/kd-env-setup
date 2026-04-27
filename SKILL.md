---
name: "kd-env-setup"
description: "苍穹环境连接配置与 OpenAPI 认证。仅当用户明确要求初始化/配置/创建苍穹环境连接、绑定环境、环境认证时触发。不由其他技能自动调用。"
version: "1.0.0"
---

# 金蝶苍穹开发环境配置

## 技能定位

本技能负责金蝶苍穹开发环境的创建与认证配置，是所有基于 kd CLI 的开发技能（包括 KWC 自定义页面开发、苍穹应用开发等）的前置依赖。

## 自动化脚本

### 定位脚本路径

脚本位于**本 SKILL.md 同级的 `scripts/` 目录**下，不在用户项目目录中，需要先定位。执行以下命令获取脚本所在目录：

```bash
SKILL_DIR=$(dirname "$(find ~/ -path '*/kd-env-setup/scripts/setup-env.mjs' -maxdepth 10 2>/dev/null | head -1)")
echo "脚本目录: $SKILL_DIR"
```

如果上述命令无结果，尝试在常见安装位置查找：

```bash
SKILL_DIR=$(dirname "$(find ~/.kcode ~/.qoder ~/.cursor ~/.config -path '*/kd-env-setup/scripts/setup-env.mjs' 2>/dev/null | head -1)")
```

> **⚠️ 必须先定位脚本路径再执行，禁止因找不到脚本就改用 CLI 命令。**

### setup-env.mjs 用法

一键完成环境创建和 OpenAPI 认证。脚本会自动检测环境是否已存在，根据情况决定是否需要创建环境。

| 参数 | 说明 | 是否必填 |
|------|------|----------|
| `--envName` | 环境名称 | 始终必填 |
| `--envUrl` | 环境 URL | 环境不存在时必填，已存在时可省略 |
| `--clientId` | Client ID | 始终必填 |
| `--clientSecret` | Client Secret | 始终必填 |
| `--username` | 用户名 | 始终必填 |

```bash
# 环境不存在时（需要创建）：
node $SKILL_DIR/setup-env.mjs --envName <环境名> --envUrl <URL> --clientId <ID> --clientSecret <Secret> --username <用户名>

# 环境已存在时（仅认证）：
node $SKILL_DIR/setup-env.mjs --envName <环境名> --clientId <ID> --clientSecret <Secret> --username <用户名>
```

脚本执行流程：

- 脚本启动后会自动检查环境是否已存在（通过 `kd env list`）
- 环境已存在时跳过创建，直接执行认证
- 环境不存在时执行完整流程：创建环境 → 认证
- 数据中心选择会自动选第一个（若数据中心不正确，需用户手动执行 `kd env auth openapi -e <name>` 重新认证）
- 执行完毕后自动验证环境配置状态

## 工作流

### 0. 前置检查：kd CLI 可用性

在执行任何环境操作前，必须先验证 kd CLI 是否已安装：

```bash
kd -v
```

- 若命令成功返回版本号，继续后续流程
- 若命令不存在（command not found），自动执行安装：

```bash
npm install -g @kdcloudjs/cli
```

安装完成后再次执行 `kd -v` 确认安装成功，然后继续后续流程。

### 1. 环境存在性检查

当用户提供了具体的环境名称或别名（如 `dev`、`sit`、`uat` 等）时，应先执行环境存在性检查：

1. 运行 `kd env list` 查看当前已配置的环境列表
2. 若目标环境已存在于列表中：
   - 不需要再让用户提供 URL、Client ID/Secret 等环境信息
   - 直接使用该环境进行后续操作（如 deploy、debug）
   - 若该环境不是当前默认环境，可通过 `kd env set target-env <name>` 切换
   - 使用 `kd env list` 确认环境认证状态
3. 只有当环境不存在时，才进入完整的环境创建和认证流程

### 2. 新建环境流程

> **⚠️ 必须通过脚本执行，禁止直接在终端运行任何 kd CLI 交互式命令。**

当环境不存在时，按以下流程执行：

**必须使用 `setup-env.mjs` 脚本完成环境配置，禁止直接执行 CLI 交互式命令。**

AI **必须**先向用户收集以下认证信息，用户未提供时应**停下来询问**：

**始终必填：**
- 环境名（envName）
- Client ID（clientId）
- Client Secret（clientSecret）
- 用户名（username）

**条件必填：**
- 环境 URL（envUrl）：环境不存在时必填，环境已存在时可省略

> 若环境已存在（如通过 `kd env create` 创建过），只需提供认证参数（clientId、clientSecret、username），脚本会自动跳过环境创建直接认证。

收集完毕后执行脚本（见「setup-env.mjs 用法」章节）。

### 3. 环境信息收集

如果目标环境不存在，或环境存在但尚未完成认证，先停下来收集这些字段：

**始终必填：**
- 环境别名
- Client ID
- Client Secret
- Username

**环境不存在时额外必填：**
- 环境 URL

其中 `data center` 不属于预先手填字段，而属于"读取后选择"的字段：

- 先有环境 URL
- 再通过 setup-env.mjs 脚本自动完成认证
- 脚本会自动读取该环境可用的数据中心列表
- 数据中心由 setup-env.mjs 脚本自动选择第一个；若自动选择的数据中心不正确，告知用户手动执行 `kd env auth openapi -e <环境名>` 重新认证并选择正确的数据中心

收集规则：

- 环境别名、环境 URL、Client ID、Client Secret、Username 这些值必须由用户手工提供
- `data center` 不要让用户自由输入，应让脚手架读取候选项后再选择
- 不要使用历史环境中的凭据去猜测新环境
- 不要因为存在 `dev`、`sit`、`base` 等别名，就自动推断这次要绑定哪个环境

交互方式规则：

- 不要假设当前一定支持弹窗或表单式输入
- 在当前常规模式下，先让用户回填手工字段，数据中心由 setup-env.mjs 脚本自动选择
- 若运行环境明确支持结构化选择工具，可以在读到数据中心列表后把候选项展示给用户选择
- 即便如此，Client Secret 这类自由文本仍应让用户手填

推荐向用户索要环境信息的格式（环境不存在时）：

```text
请补充以下环境信息：
1. env name:
2. env url:（环境已存在时可不填）
3. client id:
4. client secret:
5. username:

说明：
- 若环境已存在，只需填写 1、3、4、5，脚本会自动跳过创建直接认证
- data center 不需要先手填，后续会由脚手架读取候选项供选择
```

补充：环境配置保存在 `~/.kd` 而非项目目录；创建后必须用 `kd env list` 复核是否持久化成功；环境认证在 URL 不可达时会直接失败。

## 环境管理命令参考

- `kd env list`：查看所有环境
- `kd env info`：查看默认环境详情
- `kd env create <name> --url <url>`：创建环境
- `kd env auth openapi -e <name>`：OpenAPI 认证（由脚本自动驱动）
- `kd env set target-env <name>`：设置默认环境
- `kd env delete <name>`：删除环境

## 前置依赖

- Node.js（>= 18）
- kd CLI（`npm install -g @kdcloudjs/cli`，工作流中会自动检测并安装）
- expect 命令（macOS 自带，Linux 需安装 `expect` 包）

## 参考资源

- [环境配置指南](references/env-setup.md)
