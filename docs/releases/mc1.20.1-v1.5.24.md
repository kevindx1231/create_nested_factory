# v1.5.24 - Minecraft 1.20.1

## 简体中文

### 修复 Create 打包机拆包超过 64 个物品时被拒收的问题

- 向嵌套工厂主体或嵌套扩展接口投递时，打包机现在可以一次拆入多组物品，包括九组共 576 个物品的满包和混合物品包裹。
- 即使上一包尚未取完，下一包也可以继续送入。输入面仍需连接有效的房间端口，且房间内要有物品接收端。
- 普通物品输入仍受 64 个额度限制。比如，缓存中还剩 63 个物品时，普通输入只能再送入 1 个。输出方向、黑盒模拟、流体传输和存档格式保持不变。

### 安装与验证

适用于 Minecraft 1.20.1、Java 17、Forge 或 NeoForge 47、Create 6.0.8–6.0.x。两个加载器共用一个 JAR。请在客户端和服务器上替换旧版模组。

在 NeoForge 47.1.106 和 Forge 47.3.0 上进行了 JVM 测试，覆盖连续十个满包（共 5,760 个物品）、混合 NBT、模拟拆包、额度恢复和 NBT 读写。尚未在游戏内用实际打包机复测。

## English

### Fixed Create Packagers rejecting deliveries over 64 items

- Packagers can now unpack multiple stacks into a Nested Factory or Nested Extension Interface in one delivery. This includes mixed packages and full packages of nine stacks of 64 items each.
- The next package can arrive while items from the previous delivery are still buffered. The input face still needs a valid room port with an item consumer inside the room.
- Ordinary item inputs retain their 64-item limit. For example, with 63 items buffered, ordinary inputs can add one more. Output handling, black-box simulation, fluid transfers and the save format are unchanged.

### Installation and verification

For Minecraft 1.20.1, Java 17, Forge or NeoForge 47, and Create 6.0.8–6.0.x. Both loaders use the same JAR. Replace the previous mod file on the client and server.

JVM tests on NeoForge 47.1.106 and Forge 47.3.0 covered ten consecutive full packages (5,760 items), mixed NBT, simulated unpacking, ordinary input capacity recovery and NBT round trips. In-game testing with a physical Packager is still pending.