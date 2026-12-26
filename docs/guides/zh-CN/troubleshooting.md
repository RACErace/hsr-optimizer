# 故障排查

## GPU

### 错误：不支持 GPU 加速

- 尝试关闭浏览器后重新打开。
- WebGPU 仍属于实验性技术，不能保证在所有浏览器上稳定运行。
- 官方支持的浏览器为 Chrome、Opera 和 Edge。
- 由于 Firefox 的实现存在缺陷，优化器的 GPU 加速目前无法在 Firefox Nightly 上运行。
- 若其他浏览器无法使用，可尝试 Chrome；迄今为止它是最稳定的环境。

### 错误：GPU 加速过程崩溃或卡住

- 这可能意味着优化器存在缺陷，或浏览器的 WebGPU 实现不稳定。
- 若正在使用「GPU 加速（实验性）」优化引擎，请尝试切换至「稳定版（Stable）」引擎。
- 尝试在其他受支持的浏览器中使用优化器，首选 Chrome，也可使用 Opera 或 Edge。
- 在浏览器实验性功能设置（flags）中，确保 `#use-angle` 选项「Choose ANGLE graphics backend」未设置为 OpenGL。推荐使用 Default 或 D3D11。
- 若上述方法均无效，请在 Discord 服务器报告问题，以便开发者调查并修复。

### Mac 上的连招伤害优化运行缓慢

- 这是 Mac 上针对 Metal 编译计算着色器的方式所导致的问题。
- 开发者正在寻找解决办法；Mac 用户暂时可以尽量选择连招伤害以外的优化目标。
