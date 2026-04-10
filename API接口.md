# LeRobot Cobot Frontend API 接口文档

**版本：** v1.1
**更新日期：** 2025-04-09
**基础URL：** `http://localhost:8000/api`

---

## 目录

1. [系统信息接口](#1-系统信息接口)
2. [相机管理接口](#2-相机管理接口)
3. [串口管理接口](#3-串口管理接口)
4. [设备校准接口](#4-设备校准接口)
5. [命令管理接口](#5-命令管理接口)
6. [遥操作接口](#6-遥操作接口)
7. [数据采集接口](#7-数据采集接口)
8. [数据集管理接口](#8-数据集管理接口)
9. [模型训练接口](#9-模型训练接口)
10. [Rerun 可视化接口](#10-rerun-可视化接口)
11. [教程接口](#11-教程接口)

---

## 1. 系统信息接口

### 1.1 获取系统信息

**接口名称：** 获取系统信息
**请求方式：** GET
**接口路径：** `/system/info`

#### 请求参数
无

#### 请求示例
```http
GET /api/system/info HTTP/1.1
Host: localhost:8000
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "platform": "Linux",
    "version": "5.15.0-91-generic",
    "lerobot_path": "/home/user/lerobot_cobot_front/lerobot_cobot_front-main",
    "python_version": "3.10.12"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| code | int | 状态码，0表示成功 |
| message | string | 响应消息 |
| data | object | 响应数据 |
| data.platform | string | 操作系统平台（Linux/Windows/Darwin） |
| data.version | string | 操作系统版本号 |
| data.lerobot_path | string | LeRobot 项目根目录路径 |
| data.python_version | string | Python 解释器版本 |
---
### 1.2 健康检查
**接口名称：** 健康检查
**请求方式：** GET
**接口路径：** `/health`
#### 请求参数
无
#### 请求示例
```http
GET /api/health HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "status": "healthy",
    "timestamp": "2025-04-09T10:30:00"
  }
}
```
#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| status | string | 健康状态（healthy/unhealthy） |
| timestamp | string | 检查时间戳 |
---
## 2. 相机管理接口
### 2.1 列出可用相机
**接口名称：** 查找系统中所有可用的相机
**请求方式：** GET
**接口路径：** `/cameras/list`
#### 请求参数
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| camera_type | string | 否 | "opencv" | 相机类型：opencv, realsense, all |
#### 请求示例
```http
GET /api/cameras/list?camera_type=opencv HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "cameras": [
      {
        "name": "USB Camera",
        "type": "OpenCV",
        "id": "/dev/video0",
        "backend_api": "V4L2",
        "default_stream_profile": {
          "format": "MJPG",
          "fourcc": "MJPG",
          "width": 640,
          "height": 480,
          "fps": 30
        }
      }
    ]
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| cameras | array | 相机列表 |
| cameras[].name | string | 相机名称 |
| cameras[].type | string | 相机类型（OpenCV/RealSense） |
| cameras[].id | string | 相机标识符（设备路径或索引） |
| cameras[].backend_api | string | 后端 API（V4L2/AVFoundation/DSHOW） |
| cameras[].default_stream_profile | object | 默认流配置 |
| default_stream_profile.format | string | 格式代码 |
| default_stream_profile.fourcc | string | FOURCC 编码 |
| default_stream_profile.width | int | 宽度 |
| default_stream_profile.height | int | 高度 |
| default_stream_profile.fps | int | 帧率 |
---
### 2.2 检查相机权限
**接口名称：** 检查相机权限
**请求方式：** GET
**接口路径：** `/cameras/permission`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| device | string | 是 | 设备路径 |
#### 请求示例
```http
GET /api/cameras/permission?device=/dev/video0 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "device": "/dev/video0",
    "readable": true,
    "writable": true,
    "mode": "0666"
  }
}
```
#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| device | string | 设备路径 |
| readable | boolean | 是否可读 |
| writable | boolean | 是否可写 |
| mode | string | 权限模式（如 "0666"） |
---
### 2.3 开始相机流传输
**接口名称：** 开始相机流传输（MJPEG 格式）
**请求方式：** GET
**接口路径：** `/cameras/stream/{camera_id}`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| camera_id | string | 是 | 相机标识符（设备路径或索引，支持包含斜杠的路径如 /dev/video0） |
#### 请求示例
```http
GET /api/cameras/stream//dev/video0 HTTP/1.1
Host: localhost:8000
```
#### 返回值说明
返回 MJPEG 视频流（二进制数据），不是 JSON 格式。
**HTTP 响应头：**
```
Content-Type: multipart/x-mixed-replace; boundary=frame
Cache-Control: no-cache, no-store, must-revalidate, max-age=0
Pragma: no-cache
Expires: 0
Connection: keep-alive
Access-Control-Allow-Origin: *
```
---
### 2.4 停止相机流
**接口名称：** 停止相机流
**请求方式：** POST
**接口路径：** `/cameras/stop/{camera_id}`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| camera_id | string | 是 | 相机标识符（路径参数） |
#### 请求示例
```http
POST /api/cameras/stop//dev/video0 HTTP/1.1
Host: localhost:8000
Content-Type: application/json
{}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "camera_id": "/dev/video0",
    "stopped": true
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| camera_id | string | 相机标识符 |
| stopped | boolean | 是否已停止 |
| message | string | 可选，会话已清理时返回 |
---
### 2.5 相机心跳
**接口名称：** 相机心跳
**请求方式：** POST
**接口路径：** `/cameras/heartbeat/{cameraId}`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| cameraId | string | 是 | 相机标识符（路径参数） |
#### 请求示例
```http
POST /api/cameras/heartbeat/front_camera HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "cameraId": "front_camera",
    "alive": true,
    "timestamp": "2025-04-09T10:30:00"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| cameraId | string | 相机标识符 |
| alive | boolean | 是否存活 |
| timestamp | string | 心跳时间戳 |
---
## 3. 串口管理接口
### 3.1 列出所有串口
**接口名称：** 列出所有串口
**请求方式：** GET
**接口路径：** `/ports/list`
#### 请求参数
无
#### 请求示例
```http
GET /api/ports/list HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "ports": [
      {
        "path": "/dev/ttyACM0",
        "description": "Cobot X3 Robot Arm",
        "hwid": "USB VID:PID=0483:5740 SER=2069356A4E50 LOCATION=1-2"
      },
      {
        "path": "/dev/ttyACM1",
        "description": "Cobot X3 Teleoperator",
        "hwid": "USB VID:PID=0483:5740 SER=2069356A4E51 LOCATION=1-3"
      }
    ]
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| ports | array | 串口列表 |
| ports[].path | string | 设备路径（如 /dev/ttyACM0） |
| ports[].description | string | 设备描述 |
| ports[].hwid | string | 硬件 ID（包含 VID、PID、序列号等） |
---
### 3.2 交互式查找端口
**接口名称：** 交互式查找端口
**请求方式：** POST
**接口路径：** `/ports/find`
#### 请求参数
无（不需要请求体）
#### 请求示例
```http
POST /api/ports/find HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "find-port-a1b2c3d4",
    "status": "running"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 查找命令 ID |
| status | string | 命令状态（通常为 "running"） |
**注意：** 实际查找结果通过 WebSocket 推送，订阅命令输出查看实时日志。
---
### 3.3 检查端口权限
**接口名称：** 检查端口权限
**请求方式：** GET
**接口路径：** `/ports/permission`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| port | string | 是 | 端口路径（Query 参数） |
#### 请求示例
```http
GET /api/ports/permission?port=/dev/ttyACM0 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "port": "/dev/ttyACM0",
    "readable": true,
    "writable": true,
    "mode": "0666",
    "owner": "root",
    "group": "dialout"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| port | string | 端口路径 |
| readable | boolean | 是否可读 |
| writable | boolean | 是否可写 |
| mode | string | 权限模式（八进制字符串） |
| owner | string | 所有者用户名 |
| group | string | 所属组名 |
---
### 3.4 授予端口权限
**接口名称：** 授予端口权限
**请求方式：** POST
**接口路径：** `/ports/grant-permission`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| port | string | 是 | 端口路径 |
| sudo_password | string | 否 | sudo 密码（推荐提供，避免超时） |
#### 请求示例
```http
POST /api/ports/grant-permission HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "port": "/dev/ttyACM0",
  "sudo_password": "user_password"
}
```
#### 返回值示例（成功）
```json
{
  "code": 0,
  "message": "Permission granted successfully",
  "data": {
    "port": "/dev/ttyACM0",
    "new_mode": "0666"
  }
}
```
#### 返回值示例（失败）
```json
{
  "code": 1004,
  "message": "Failed to grant permission"
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| port | string | 端口路径 |
| new_mode | string | 新的权限模式（通常为 "0666"） |
---
## 4. 设备校准接口
### 4.1 检查校准配置文件
**接口名称：** 检查是否存在校准配置文件
**请求方式：** POST
**接口路径：** `/calibrate/check-config`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| arm_type | string | 是 | 机械臂类型（so101_leader, so101_follower, so100_leader, so100_follower, bi_so100_leader, bi_so100_follower） |
| port | string | 条件 | 单臂端口（单臂时必填） |
| left_arm_port | string | 条件 | 左臂端口（双臂时必填） |
| right_arm_port | string | 条件 | 右臂端口（双臂时必填） |
| arm_id | string | 是 | 机械臂 ID |
#### 请求示例
```http
POST /api/calibrate/check-config HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "arm_type": "so101_follower",
  "port": "/dev/ttyACM0",
  "arm_id": "robot_1"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "exists": true,
    "path": "/path/to/calibration/robots/so101_follower/robot_1.json"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| exists | boolean | 配置文件是否存在 |
| path | string | 配置文件路径 |
---
### 4.2 启动校准流程
**接口名称：** 启动校准流程
**请求方式：** POST
**接口路径：** `/calibrate/start`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| arm_type | string | 是 | 机械臂类型 |
| port | string | 条件 | 单臂端口（单臂时必填） |
| left_arm_port | string | 条件 | 左臂端口（双臂时必填） |
| right_arm_port | string | 条件 | 右臂端口（双臂时必填） |
| arm_id | string | 是 | 机械臂 ID |
#### 请求示例
```http
POST /api/calibrate/start HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "arm_type": "so101_follower",
  "port": "/dev/ttyACM0",
  "arm_id": "robot_1"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "session_id": "550e8400-e29b-41d4-a716-446655440000",
    "message": "校准会话已启动，设备已连接"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| session_id | string | 校准会话 ID，后续步骤需要使用 |
| message | string | 提示信息 |
---
### 4.3 使用已有校准文件
**接口名称：** 使用已有的校准文件
**请求方式：** POST
**接口路径：** `/calibrate/use-existing`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/use-existing HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已成功应用现有校准文件"
  }
}
```
---
### 4.4 设置中间位置
**接口名称：** 设置中间位置
**请求方式：** POST
**接口路径：** `/calibrate/set-middle`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/set-middle HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "homing_offsets": {
      "motor_1": 2048,
      "motor_2": 2048
    },
    "message": "中间位置已设置",
    "step": "middle_set"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| homing_offsets | object | 归零偏移量 |
| message | string | 提示信息 |
| step | string | 当前步骤 |
---
### 4.5 开始记录运动范围
**接口名称：** 开始记录运动范围
**请求方式：** POST
**接口路径：** `/calibrate/start-recording`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/start-recording HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "开始记录运动范围，请移动机械臂到各个关节的最大和最小角度"
  }
}
```
---
### 4.6 获取记录状态
**接口名称：** 获取当前记录状态（用于实时显示）
**请求方式：** GET
**接口路径：** `/calibrate/recording-status/{session_id}`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID（路径参数） |
#### 请求示例
```http
GET /api/calibrate/recording-status/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "recording": true,
    "positions": [
      {
        "motor": "motor_1",
        "min": 1024,
        "current": 2048,
        "max": 3072
      }
    ]
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| recording | boolean | 是否正在记录 |
| positions | array | 各关节位置信息 |
| positions[].motor | string | 电机名称 |
| positions[].min | int | 最小位置 |
| positions[].current | int | 当前位置 |
| positions[].max | int | 最大位置 |
---
### 4.7 停止记录运动范围
**接口名称：** 停止记录运动范围并验证
**请求方式：** POST
**接口路径：** `/calibrate/stop-recording`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/stop-recording HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例（成功）
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "运动范围记录完成",
    "mins": {
      "motor_1": 1024,
      "motor_2": 1024
    },
    "maxes": {
      "motor_1": 3072,
      "motor_2": 3072
    }
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| message | string | 提示信息 |
| mins | object | 各关节最小位置 |
| maxes | object | 各关节最大位置 |
---
### 4.8 保存校准结果
**接口名称：** 保存校准结果
**请求方式：** POST
**接口路径：** `/calibrate/save`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/save HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "校准成功完成",
    "config_path": "/path/to/calibration/robots/so101_follower/robot_1.json"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| message | string | 提示信息 |
| config_path | string | 校准文件保存路径 |
---
### 4.9 取消校准
**接口名称：** 取消校准
**请求方式：** POST
**接口路径：** `/calibrate/cancel`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| session_id | string | 是 | 校准会话 ID |
#### 请求示例
```http
POST /api/calibrate/cancel HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "校准已安全取消"
  }
}
```
---
## 5. 命令管理接口
### 5.1 查询命令状态
**接口名称：** 查询命令状态
**请求方式：** GET
**接口路径：** `/commands/status`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID（Query 参数） |
#### 请求示例
```http
GET /api/commands/status?commandId=teleop-a1b2c3d4 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "teleop-a1b2c3d4",
    "status": "running",
    "pid": 12345,
    "startTime": "2025-04-09T10:30:00",
    "outputLength": 1024
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 命令 ID |
| status | string | 状态（running/completed/stopped） |
| pid | int | 进程 ID |
| startTime | string | 开始时间 |
| endTime | string | 结束时间（已完成时） |
| exitCode | int | 退出码 |
| outputLength | int | 输出日志长度 |
---
### 5.2 获取命令输出
**接口名称：** 获取命令输出
**请求方式：** GET
**接口路径：** `/commands/output`
#### 请求参数
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| commandId | string | 是 | - | 命令 ID |
| offset | int | 否 | 0 | 偏移量 |
| limit | int | 否 | 1000 | 限制条数 |
#### 请求示例
```http
GET /api/commands/output?commandId=teleop-a1b2c3d4&offset=0&limit=100 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "teleop-a1b2c3d4",
    "output": "[2025-04-09 10:30:00] Starting teleoperation...\n[2025-04-09 10:30:01] Connected to robot\n...",
    "offset": 0,
    "limit": 100,
    "totalLength": 2048
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 命令 ID |
| output | string | 命令输出日志 |
| offset | int | 当前偏移量 |
| limit | int | 限制条数 |
| totalLength | int | 总输出长度 |
---
### 5.3 列出所有命令
**待前端实现** - 此接口后端已实现，前端尚未对接
**接口名称：** 列出所有命令
**请求方式：** GET
**接口路径：** `/commands/list`
#### 请求参数
无
#### 请求示例
```http
GET /api/commands/list HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commands": [
      {
        "commandId": "teleop-a1b2c3d4",
        "status": "running",
        "pid": 12345,
        "startTime": "2025-04-09T10:30:00"
      }
    ],
    "total": 1
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commands | array | 命令列表 |
| total | int | 命令总数 |
---
### 5.4 急停保持位
**待前端实现** - 此接口后端已实现，前端尚未对接
**接口名称：** 急停保持位
**请求方式：** POST
**接口路径：** `/commands/emergency-hold`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 当前遥操作 commandId |
#### 请求示例
```http
POST /api/commands/emergency-hold HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "teleop-a1b2c3d4"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "teleop-a1b2c3d4",
    "status": "running",
    "emergencyHold": true
  }
}
```
---
### 5.5 停止命令（泄力）
**接口名称：** 停止命令（泄力）
**请求方式：** POST
**接口路径：** `/commands/stop`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |
#### 请求示例
```http
POST /api/commands/stop HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "teleop-a1b2c3d4"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "teleop-a1b2c3d4",
    "status": "stopped",
    "exitCode": -15
  }
}
```
---
### 5.6 命令执行-校准
**接口名称：** 执行校准命令
**请求方式：** POST
**接口路径：** `/commands/calibrate`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| arm_type | string | 是 | 机械臂类型 |
| port | string | 否 | 单臂端口 |
| left_arm_port | string | 否 | 左臂端口（双臂时使用） |
| right_arm_port | string | 否 | 右臂端口（双臂时使用） |
| arm_id | string | 是 | 机械臂 ID |
#### 请求示例
```http
POST /api/commands/calibrate HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "arm_type": "so101_follower",
  "port": "/dev/ttyACM0",
  "arm_id": "robot_1"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "calibrate-a1b2c3d4",
    "status": "running",
    "pid": 12345
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 命令 ID |
| status | string | 命令状态 |
| pid | int | 进程 ID |
---
### 5.7 命令执行-录制
**接口名称：** 执行录制命令
**请求方式：** POST
**接口路径：** `/commands/record`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| robot_type | string | 是 | 机器人类型 |
| robot_port | string | 是 | 机器人端口 |
| robot_id | string | 否 | 机器人 ID |
| teleop_type | string | 是 | 遥操器类型 |
| teleop_port | string | 是 | 遥操器端口 |
| teleop_id | string | 否 | 遥操器 ID |
| dataset_path | string | 是 | 数据集保存路径 |
| dataset_name | string | 是 | 数据集名称 |
| fps | int | 否 | 帧率 |
| num_episodes | int | 否 | episode 数量 |
| episode_time_s | int | 否 | 单个 episode 时长（秒） |
| reset_time_s | int | 否 | 重置时长（秒） |
| single_task | string | 否 | 任务描述 |

#### 请求示例
```http
POST /api/commands/record HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "robot_type": "so101_follower",
  "robot_port": "/dev/ttyACM0",
  "robot_id": "robot_1",
  "teleop_type": "so101_leader",
  "teleop_port": "/dev/ttyACM1",
  "teleop_id": "teleop_1",
  "dataset_path": "/home/user/datasets",
  "dataset_name": "my_dataset",
  "num_episodes": 5,
  "fps": 30
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "record-a1b2c3d4",
    "status": "running",
    "pid": 18901
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 命令 ID |
| status | string | 命令状态 |
| pid | int | 进程 ID |
---
## 6. 遥操作接口
### 6.1 执行遥操命令
**接口名称：** 执行遥操命令
**请求方式：** POST
**接口路径：** `/commands/teleoperate`
#### 请求参数
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| robot_type | string | 是 | - | 机器人类型 |
| robot_port | string | 条件 | - | 机器人端口（单臂） |
| robot_left_arm_port | string | 条件 | - | 左臂端口（双臂） |
| robot_right_arm_port | string | 条件 | - | 右臂端口（双臂） |
| robot_id | string | 是 | - | 机器人 ID |
| teleop_type | string | 是 | - | 遥操器类型 |
| teleop_port | string | 条件 | - | 遥操器端口（单臂） |
| teleop_left_arm_port | string | 条件 | - | 左臂端口（双臂） |
| teleop_right_arm_port | string | 条件 | - | 右臂端口（双臂） |
| teleop_id | string | 是 | - | 遥操器 ID |
| enable_cameras | boolean | 否 | false | 是否启用相机 |
| cameras | object | 条件 | - | 相机配置（enable_cameras=true 时必填） |
| fps | int | 否 | 30 | 帧率 |
| display_data | boolean | 否 | false | 是否显示数据界面 |
| display_ip | string | 否 | - | 远程显示 IP |
| display_port | int | 否 | - | 远程显示端口 |
| display_compressed_images | boolean | 否 | false | 是否压缩图像 |
#### 请求示例
```http
POST /api/commands/teleoperate HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "robot_type": "cobot_x3",
  "robot_port": "/dev/ttyACM0",
  "robot_id": "robot_1",
  "teleop_type": "cobot_x3",
  "teleop_port": "/dev/ttyACM1",
  "teleop_id": "teleop_1",
  "enable_cameras": true,
  "cameras": {
    "front": {
      "type": "opencv",
      "index_or_path": "/dev/video0",
      "width": 640,
      "height": 480,
      "fps": 30,
      "fourcc": "MJPG",
      "rotation": "ROTATE_180"
    }
  },
  "fps": 30,
  "display_data": true
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "teleop-a1b2c3d4",
    "status": "running",
    "command": "lerobot-teleoperate --robot.type=cobot_x3 ...",
    "rerunUrl": "/api/rerun/proxy",
    "pid": 12345
  }
}
```
#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 命令 ID |
| status | string | 状态 |
| command | string | 完整命令行 |
| rerunUrl | string | Rerun 可视化 URL（本地模式） |
| pid | int | 进程 ID |

---

## 7. 数据采集接口

### 7.1 启动数据采集

**接口名称：** 启动数据采集脚本
**请求方式：** POST
**接口路径：** `/record/start`

#### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| robot_type | string | 是 | - | 机器人类型 |
| robot_port | string | 是 | - | 机器人端口 |
| robot_id | string | 否 | "robot" | 机器人 ID |
| robot_cameras | object | 否 | - | 相机配置 |
| teleop_type | string | 是 | - | 遥操器类型 |
| teleop_port | string | 是 | - | 遥操器端口 |
| teleop_id | string | 否 | "teleop" | 遥操器 ID |
| dataset_path | string | 是 | - | 数据集保存路径 |
| dataset_name | string | 是 | - | 数据集名称 |
| dataset_fps | int | 否 | 30 | 数据集帧率 |
| dataset_num_episodes | int | 否 | 5 | episode 数量 |
| dataset_single_task | string | 否 | "" | 任务描述 |
| dataset_episode_time_s | int | 否 | 30 | 单个 episode 时长（秒） |
| dataset_reset_time_s | int | 否 | 20 | 重置时长（秒） |
| dataset_push_to_hub | boolean | 否 | false | 是否推送到 Hub |
| display_data | boolean | 否 | false | 是否显示数据 |
| display_ip | string | 否 | - | 远程显示 IP |

#### 请求示例
```http
POST /api/record/start HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "robot_type": "cobot_x3",
  "robot_port": "/dev/ttyACM0",
  "teleop_type": "cobot_x3",
  "teleop_port": "/dev/ttyACM1",
  "dataset_path": "/home/user/datasets",
  "dataset_name": "my_dataset",
  "dataset_num_episodes": 5,
  "display_data": true
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "record-a1b2c3d4",
    "status": "running",
    "command": "lerobot-record-socket ...",
    "rerunUrl": "/api/rerun/proxy",
    "pid": 18901
  }
}
```

---

### 7.2 连接 Socket

**接口名称：** 连接到录制 Socket 服务
**请求方式：** POST
**接口路径：** `/record/connect-socket`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/connect-socket HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "连接成功",
    "connected": true
  }
}
```

---

### 7.3 获取未读消息

**接口名称：** 获取未读 Socket 消息
**请求方式：** POST
**接口路径：** `/record/latest-message`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/latest-message HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "record-a1b2c3d4",
    "messages": [
      "{\"event\": \"episode_start\", \"episode_index\": 0}",
      "{\"event\": \"episode_complete\", \"episode_index\": 0, \"total_frames\": 900}"
    ]
  }
}
```

---

### 7.4 开始采集 Episode

**接口名称：** 开始采集新一轮
**请求方式：** POST
**接口路径：** `/record/start-episode`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/start-episode HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已发送开始采集信号"
  }
}
```

---

### 7.5 停止录制

**接口名称：** 停止录制
**请求方式：** POST
**接口路径：** `/record/stop`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/stop HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已发送停止信号"
  }
}
```

---

### 7.6 重新录制

**接口名称：** 重新录制当前 Episode
**请求方式：** POST
**接口路径：** `/record/rerecord`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/rerecord HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已发送重新录制信号"
  }
}
```

---

### 7.7 进入下一轮

**接口名称：** 进入下一轮
**请求方式：** POST
**接口路径：** `/record/next-episode`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/next-episode HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已发送下一轮信号"
  }
}
```

---

### 7.8 回正完成

**接口名称：** 通知回正完成
**请求方式：** POST
**接口路径：** `/record/reset-done`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/reset-done HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "已发送回正完成信号"
  }
}
```

---

### 7.9 取消录制

**接口名称：** 取消录制并终止进程
**请求方式：** POST
**接口路径：** `/record/cancel`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID |

#### 请求示例
```http
POST /api/record/cancel HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "commandId": "record-a1b2c3d4"
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "message": "录制已取消",
    "commandId": "record-a1b2c3d4"
  }
}
```
---
### 7.10 获取录制状态
**接口名称：** 获取录制状态
**请求方式：** GET
**接口路径：** `/record/status`
#### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| commandId | string | 是 | 命令 ID（Query 参数） |
#### 请求示例
```http
GET /api/record/status?commandId=record-a1b2c3d4 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "record-a1b2c3d4",
    "status": "running",
    "pid": 18901,
    "exitCode": null
  }
}
```
---
### 7.11 获取录制输出
**接口名称：** 获取录制输出
**请求方式：** GET
**接口路径：** `/record/output`
#### 请求参数
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| commandId | string | 是 | - | 命令 ID |
| offset | int | 否 | 0 | 偏移量 |
| limit | int | 否 | 1000 | 限制条数 |
#### 请求示例
```http
GET /api/record/output?commandId=record-a1b2c3d4 HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "record-a1b2c3d4",
    "lines": ["输出已重定向到后端终端，请查看后端日志"],
    "total": 1,
    "offset": 0,
    "limit": 1000
  }
}
```
---
### 7.12 列出录制任务
**接口名称：** 列出所有录制任务
**请求方式：** GET
**接口路径：** `/record/list`

#### 请求参数
无
#### 请求示例
```http
GET /api/record/list HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commands": [
      {
        "commandId": "record-a1b2c3d4",
        "status": "running",
        "pid": 18901,
        "exitCode": null
      }
    ],
    "total": 1
  }
}
```
---
## 8. 数据集管理接口
### 8.1 列出本地数据集
**待前端实现** - 此接口后端已实现，前端尚未对接
**接口名称：** 列出本地缓存下的数据集
**请求方式：** GET
**接口路径：** `/datasets/local-list`
#### 请求参数
无
#### 请求示例
```http
GET /api/datasets/local-list HTTP/1.1
Host: localhost:8000
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "root": "/home/user/.cache/huggingface/lerobot",
    "datasets": [
      {
        "name": "cobot_pick_place_001",
        "path": "/home/user/.cache/huggingface/lerobot/cobot_pick_place_001",
        "status": "flat",
        "episodes": []
      },
      {
        "name": "cobot_assemble_002",
        "path": "/home/user/.cache/huggingface/lerobot/cobot_assemble_002",
        "status": "nested_single",
        "episodes": ["000000"]
      }
    ]
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| root | string | 数据集缓存根目录 |
| datasets | array | 数据集列表 |
| datasets[].name | string | 数据集名称 |
| datasets[].path | string | 完整路径 |
| datasets[].status | string | 结构状态（flat/nested_single/nested_multi/invalid） |
| datasets[].episodes | array | Episode 编号列表 |

---

### 8.2 启动数据集合并
**待前端实现** - 此接口后端已实现，前端尚未对接
**接口名称：** 启动数据集合并任务
**请求方式：** POST
**接口路径：** `/datasets/merge`
#### 请求参数
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| new_repo_id | string | 是 | - | 合并后的新数据集名称 |
| repo_ids | array | 是 | - | 要合并的数据集列表（至少2个） |
| flatten | boolean | 否 | true | 是否先压平嵌套结构 |
| root | string | 否 | 默认缓存目录 | 数据集缓存根目录 |
#### 请求示例
```http
POST /api/datasets/merge HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "new_repo_id": "merged_dataset_001",
  "repo_ids": ["cobot_pick_place_001", "cobot_assemble_002"],
  "flatten": true
}
```
#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "ds-merge-a1b2c3d4",
    "status": "running",
    "command": "bash -c 'export HF_LEROBOT_HOME=...'",
    "pid": 15678,
    "output_repo_id": "merged_dataset_001",
    "output_dir": "/home/user/.cache/huggingface/lerobot/merged_dataset_001"
  }
}
```
#### 返回值说明
| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 合并任务 ID |
| status | string | 任务状态 |
| command | string | 完整执行命令 |
| pid | int | 进程 ID |
| output_repo_id | string | 输出数据集名称 |
| output_dir | string | 输出数据集路径 |
---
## 9. 模型训练接口
### 9.1 列出可用于训练的数据集

 **待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 列出可用于训练的数据集
**请求方式：** GET
**接口路径：** `/train/datasets`

#### 请求参数
无

#### 请求示例
```http
GET /api/train/datasets HTTP/1.1
Host: localhost:8000
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "datasets": [
      {
        "name": "cobot_pick_place_001",
        "episodes": ["000000", "000001", "000002"]
      }
    ]
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| datasets | array | 数据集列表 |
| datasets[].name | string | 数据集名称 |
| datasets[].episodes | array | Episode 编号列表 |

---

### 9.2 启动训练任务

**待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 启动训练任务
**请求方式：** POST
**接口路径：** `/train/start`

#### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| dataset_name | string | 是 | - | 数据集名称 |
| episode_index | int | 否 | 第一个 episode | Episode 索引（0-based） |
| policy_type | string | 否 | "act" | 策略类型 |
| job_name | string | 否 | "act_train" | 任务名称 |
| output_dir | string | 否 | "outputs/train/{job_name}" | 输出目录 |
| steps | int | 否 | 300000 | 训练步数 |
| batch_size | int | 否 | 4 | 批次大小 |
| device | string | 否 | "cuda" | 训练设备（cuda/cpu） |
| wandb_enable | boolean | 否 | false | 是否启用 W&B 日志 |
| push_to_hub | boolean | 否 | false | 是否推送到 Hub |
| dataset_revision | string | 否 | "v3.0" | 数据集版本 |

#### 请求示例
```http
POST /api/train/start HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "dataset_name": "cobot_pick_place_001",
  "episode_index": 0,
  "policy_type": "act",
  "job_name": "my_training",
  "steps": 100000,
  "batch_size": 8,
  "device": "cuda"
}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "commandId": "train-a1b2c3d4",
    "status": "running",
    "command": "lerobot-train --dataset.repo_id=...",
    "pid": 25678
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| commandId | string | 训练任务 ID |
| status | string | 任务状态 |
| command | string | 完整执行命令 |
| pid | int | 进程 ID |

---

## 10. Rerun 可视化接口

### 10.1 代理 Rerun 请求

> **待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 代理所有到 Rerun 服务器的请求
**请求方式：** GET/POST/PUT/DELETE/OPTIONS/HEAD/PATCH
**接口路径：** `/rerun/proxy{path:path}`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| path | string | 是 | Rerun 服务器路径（路径参数） |

#### 请求示例
```http
GET /api/rerun/proxy/ HTTP/1.1
Host: localhost:8000
```

#### 返回值说明
返回 Rerun 服务器的响应内容（HTML、JavaScript、WebSocket 等）。

**注意：** 此接口用于解决 CORS 跨域问题，前端应通过此代理访问 Rerun 服务。

---

### 10.2 检查 Rerun 状态

> **待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 检查 Rerun 服务器状态
**请求方式：** GET
**接口路径：** `/rerun/status`

#### 请求参数
无

#### 请求示例
```http
GET /api/rerun/status HTTP/1.1
Host: localhost:8000
```

#### 返回值示例（运行中）
```json
{
  "code": 0,
  "message": "Rerun server is running",
  "data": {
    "running": true,
    "url": "http://127.0.0.1:9876",
    "viewer_status": "running"
  }
}
```

#### 返回值示例（未运行）
```json
{
  "code": 1,
  "message": "Rerun server is not running",
  "data": {
    "running": false,
    "error": "Connection refused",
    "viewer_status": null
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| running | boolean | Rerun 服务器是否可访问 |
| url | string | Rerun 服务器地址 |
| viewer_status | string | Viewer 进程状态 |
| error | string | 错误信息（未运行时） |

---

### 10.3 启动 Rerun Viewer

> **待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 启动 Rerun Viewer
**请求方式：** POST
**接口路径：** `/rerun/start`

#### 请求参数
无

#### 请求示例
```http
POST /api/rerun/start HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Rerun viewer started successfully",
  "data": {
    "commandId": "rerun-viewer",
    "status": "running",
    "url": "http://127.0.0.1:9876",
    "pid": 20123
  }
}
```

---

### 10.4 停止 Rerun Viewer

> **待前端实现** - 此接口后端已实现，前端尚未对接

**接口名称：** 停止 Rerun Viewer
**请求方式：** POST
**接口路径：** `/rerun/stop`

#### 请求参数
无

#### 请求示例
```http
POST /api/rerun/stop HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{}
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Rerun viewer已停止",
  "data": {
    "commandId": "rerun-viewer",
    "status": "stopped",
    "exitCode": -15
  }
}
```

---

## 11. 教程接口

### 11.1 获取教程目录树

**接口名称：** 获取教程目录树
**请求方式：** GET
**接口路径：** `/tutorials/tree`

#### 请求参数
无

#### 请求示例
```http
GET /api/tutorials/tree HTTP/1.1
Host: localhost:8000
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "tree": {
      "getting_started": [
        {
          "name": "installation",
          "path": "getting_started/installation.md"
        },
        {
          "name": "quickstart",
          "path": "getting_started/quickstart.md"
        }
      ],
      "advanced": [
        {
          "name": "calibration",
          "path": "advanced/calibration.md"
        }
      ]
    }
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| tree | object | 教程目录树 |
| tree.{category} | array | 分类下的教程列表 |
| tree.{category}[].name | string | 教程名称（不含扩展名） |
| tree.{category}[].path | string | 教程相对路径 |

---

### 11.2 获取教程内容

**接口名称：** 获取教程内容
**请求方式：** GET
**接口路径：** `/tutorials/content`

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| path | string | 是 | 教程文件路径（Query 参数） |

#### 请求示例
```http
GET /api/tutorials/content?path=getting_started/installation.md HTTP/1.1
Host: localhost:8000
```

#### 返回值示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "path": "getting_started/installation.md",
    "content": "# 安装指南\n\n## 系统要求\n\n...",
    "lastModified": "1712649600.0"
  }
}
```

#### 返回值说明

| 字段 | 类型 | 说明 |
|------|------|------|
| path | string | 教程文件路径 |
| content | string | Markdown 内容 |
| lastModified | string | 最后修改时间戳 |

---

## WebSocket 事件说明

### 订阅命令输出

**事件名：** `subscribe_command`
**用途：** 订阅命令的实时输出

**客户端发送：**
```javascript
socket.emit("subscribe_command", { commandId: "teleop-a1b2c3d4" })
```

**服务端推送：**
```json
{
  "type": "command_output",
  "commandId": "teleop-a1b2c3d4",
  "line": "[INFO] Starting teleoperation...",
  "level": "info"
}
```

---

### 订阅录制进度

**事件名：** `subscribe_record`
**用途：** 订阅录制的实时消息

**客户端发送：**
```javascript
socket.emit("subscribe_record", { commandId: "record-a1b2c3d4" })
```

**服务端推送：**
```json
{
  "type": "message",
  "data": "{\"event\": \"episode_start\", \"episode_index\": 0}"
}
```

---

### 手动更新关节值

**事件名：** `calibrate_manual_joint_update`
**用途：** 发送手动输入的关节值进行校准

**客户端发送：**
```javascript
socket.emit("calibrate_manual_joint_update", {
  sessionId: "550e8400-e29b-41d4-a716-446655440000",
  joints: {
    "motor_1": 2048,
    "motor_2": 2048,
    "motor_3": 2048
  }
})
```

**服务端响应：**
```json
{
  "success": true,
  "message": "关节值已更新"
}
```

---

## 通用响应格式

所有接口均使用统一的响应格式：

### 成功响应
```json
{
  "code": 0,
  "message": "Success",
  "data": { ... }
}
```

### 错误响应
```json
{
  "code": 1000,
  "message": "错误信息",
  "error": "详细错误描述"
}
```

### HTTP 错误响应
```json
{
  "detail": "错误详情"
}
```

---

## 常见错误码

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 1000 | 通用错误 |
| 1002 | 不支持的文件类型 |
| 1004 | 授权失败 |
| 1006 | 文件或目录不存在 |
| 2000 | 系统内部错误 |
| 400 | 请求参数错误（HTTP） |
| 404 | 资源不存在（HTTP） |
| 500 | 服务器内部错误（HTTP） |
| 503 | 服务不可用（HTTP） |

---

## 注意事项

1. **认证与授权：** 当前版本暂无认证机制，生产环境建议添加 JWT 或其他认证方式。

2. **CORS 配置：** 后端已配置 CORS，允许跨域请求。

3. **WebSocket 连接：** 实时数据推送需要通过 WebSocket 连接，请使用 Socket.IO 客户端库。

4. **文件路径：** Windows 和 Linux 的路径分隔符不同，请注意兼容性。

5. **权限管理：** 串口和相机设备需要适当的系统权限，必要时使用 `sudo` 授权。

6. **资源释放：** 使用完相机、串口等设备后，请及时调用停止接口释放资源。

7. **进程管理：** 长时间运行的命令（如训练、录制）会通过后台进程执行，可通过 commandId 查询状态和日志。

8. **数据集路径：** 数据集默认存储在 `~/.cache/huggingface/lerobot/` 目录下。

9. **校准文件：** 校准文件保存在项目本地的 `calibration/` 目录下，按设备类型和 ID 组织。

10. **Rerun 可视化：** Rerun 服务默认运行在 `127.0.0.1:9876`，通过代理接口访问以避免 CORS 问题。

---

## 联系方式

如有问题，请联系开发团队或查阅项目文档。

**文档版本：** v1.1
**最后更新：** 2025-04-09
