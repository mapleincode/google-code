# google-code

Google Authenticator TOTP 验证码命令行工具：根据 Base32 种子（secret）生成当前 6 位动态验证码，支持将种子缓存到本机文件，之后免参数直接取码。

## Install

```javascript
npm install google-code -g
```

私有源安装：

```bash
npm install git+ssh://git@git.vvcat.cn:private-module/google-code.git -g
# 或
npm install git+ssh://git@github.com:mapleincode/google-code.git -g
```

## Usage

```javascript

// get by code
gcode <code>

// save code to cache
gcode -s <code>

// get by cache
gcode
```

示例：

```bash
gcode JBSWY3DPEHPK3PXP        # 用种子生成当前验证码
gcode -s JBSWY3DPEHPK3PXP     # 生成验证码并把种子保存到 ~/.gcrc
gcode                         # 读取 ~/.gcrc 中的种子生成验证码
gcode -v                      # 查看版本
```

`<code>` 为 Google Authenticator 的 Base32 种子（添加账号时"无法扫描条形码"显示的密钥），不是 6 位验证码本身。

## 种子缓存与安全说明

- 种子缓存文件为 `~/.gcrc`（用户主目录下），内容为明文种子。
- TOTP 种子属于敏感凭据：写入时以 `0600` 权限创建，且每次运行都会将已存在的 `.gcrc` 权限收紧为 `600`（仅本人可读写）。
- 请勿将种子提交到代码仓库或写入共享文档；多人共用机器时注意主目录权限。
- 未提供种子参数且 `~/.gcrc` 不存在时会报错 `code must be string`；种子非法时报错 `error code and error getCode`。

## 依赖

- [commander](https://www.npmjs.com/package/commander)：命令行解析
- [google_authenticator](https://www.npmjs.com/package/google_authenticator)：TOTP 算法实现

## 说明

本包为 CLI 工具（`bin: gcode`），入口 `index.js`，无对外 Node API；如需在代码中生成验证码，可直接使用 `google_authenticator`：

```js
const { authenticator } = require('google_authenticator');
console.log(new authenticator().getCode('JBSWY3DPEHPK3PXP'));
```