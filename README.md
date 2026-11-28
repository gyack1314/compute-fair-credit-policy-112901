# 算力额度规则的公平编译与跨池再分派

slice 为一个模拟执行片。基线负荷按已记账工作量统计，申请与真正释放的事件分开。恢复租约保留 logicalWork 标识。两个池报告的 unitsPerSlice 不同，声明用 credit 作为统一量纲。 capacities 的值用 credit，near 报一个 raw slice 折算两个 credit。物理 release 未到前旧池仍占额度。

资料目录 inputs 包含 pool.quota、replay.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
