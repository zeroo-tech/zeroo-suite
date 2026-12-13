# zeroo-tech

**智能物联（AIoT）云边端一体化快速集成开发套件**

![zeroo-tech 架构图](docs/assets/architecture.jpeg)

---

## 这是什么

说白了：
1、让智能传感设备接入简单化、轻量化（gb28181、onvif、sdk）。
2、让标准协议接入标准化、私有协议接入插件化，设备模型（设备、通道、类型、能力集）归一化。
3、让视频的传输、存储、多协议、多终端适配归一化。（rtmp/http-flv/rtsp/webrtc H264/H265/AAC/G711 live/vod 更详细的能力见zeroo-media-fusion仓库）
4、让设备端、平台端、客户端可自闭环。

## 有哪些东西

| 组件 | 在哪 | 干什么 |
| --- | --- | --- |
| **zeroo-web-server** | 云端 | 设备建模、通道管理、录像编排、鉴权、REST API（Go） | zero-agent 私有插件宿主 |
| **zeroo-media-fusion** | 边缘 | ZMS 流媒体分发、ZCS 录像存储 |
| **zeroo-client** | 桌面端 | Windows/Linux 桌面客户端，预览 / 回放 / 云台 |
| **zeroo-smart-device** | 设备 | GB28181、ONVIF 摄像机，自研 IPC，边缘传感器 |

链路是通的：设备 → 边缘 → 云端调度 → 客户端，任何一跳都能单独替换。

