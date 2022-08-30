# Insipid 系统组成

## Insipid Desktop
用户界面，由`Electron`实现（`未来可能通过Qt重构`）
## Insipid Origin
数据起源服务，用于承接Insipid Desktop需要的数据
## Insipid Executor
执行器，实际执行安装/卸载/下载/运行脚本等功能，由Go实现，默认情况下会由Insipid Desktop捆绑安装