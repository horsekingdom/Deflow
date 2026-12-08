***此项目仍然在实习学习 如果有大佬能提出建议 必将感激不尽***
Deflow · 建筑能耗智能诊断平台
> 把楼控系统（BA）导出的运行数据丢进去，几分钟得到一份带图表的节能诊断报告——哪里在浪费电、浪费多少、可能是什么原因。数据全程在浏览器本机解析，不上传任何服务器。
A lightweight, browser-local building energy diagnosis tool. No upload, no cloud.
核心特性
开箱即用：解压后双击 `app/Deflow启动器.exe` 打开图形界面（非命令行）；打不开就用 `一键启动_备用.bat`，或直接双击 `index.html`
多种数据接入：Excel / CSV / ZIP 压缩包 / 整个文件夹批量导入，多张表逐表核对字段
智能诊断：内置规则（小温差、低负荷、频繁启停、不规律停机等），按设备给出问题清单与国标参考对比
逐设备 COP 可配置：识别到几台设备就列几个输入框，默认 4.0，金额按各设备 COP 反推
时间筛选：全部 / 近一周 / 近一月 / 近一年，趋势图与柱状图联动
报告导出：诊断完成后导出 Word / PDF / Excel / CSV 四种格式的企业节能诊断报告
隐私优先：离线运行，无账号、无遥测、无网络上传
> 界面预览图见压缩包内 `screenshots/` 目录（监控大屏、双纵轴趋势、逐设备 COP、停机识别、全场景管家、安装向导）。
快速开始
下载本仓库的 `Deflow.zip` 并解压。
进入 `app/` 目录，双击 `Deflow启动器.exe`。
exe 被安全软件拦截时，双击 `一键启动_备用.bat`；仍不行就直接双击 `index.html`。
首页点「数据接入」，选文件 / 压缩包 / 文件夹，核对字段后开始诊断。
诊断完成后点右上角「导出报告」，选择 Word / PDF / Excel / CSV。
源码运行（Python）：
```bash
cd engine
pip install -r requirements.txt
python web_app.py
```
浏览器打开 `http://127.0.0.1:8000`。
原生界面 HTML / CSS / JavaScript（苹果风格 Bento 布局）
图表	Apache ECharts（本地离线）
表格解析	SheetJS xlsx（本地离线）
压缩包	JSZip（本地离线）
启动器	Go（Win32 GUI）
后端	Python + FastAPI + pandas + openpyxl
数据红线
金额是粗估（COP≈4、电价 0.83 元/kWh），非实测节电，不能作为结算或审计依据。
停机只提示"原因未知"，不判定故障，需人工核对运维记录。
国标对比仅供参考，是否达标由客户自行判断。
路线图
数据适配层：编码嗅探、分隔符识别、时间格式归一、单位换算
设备点位自动发现与语义映射（BACnet / Modbus 网关原型）
设计系统与 UI 统一重构
内置演示数据集与合成器
许可
MIT License，详见 `LICENSE`。欢迎 Issue / PR。
> 本项目为学习与演示用途，诊断结论仅供前期筛查参考，正式节能改造请咨询专业机构。
***此项目仍然在实习学习 如果有大佬能提出建议 必将感激不尽***
