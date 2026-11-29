# 2026-11-24-03 · 本机模型 ComfyUI 自启动与 Qwen-Edit 排查

## 起因

用户点本机模型出分镜图，任务 128–131 全部失败：

`ComfyUI 没起来（http://127.0.0.1:8188 连不上）...本机图片/视频模型要先启动 ComfyUI 服务`

用户明确反馈：页面上写「本机模型不可用」没有意义，**要的是能自动启动**。

## 处理

### 1. 管家自动拉起 ComfyUI

`compute-node/model_broker.py`：

- 新增 `_ensure_comfyui()`：本地任务进来时先探 `GET /system_stats`；
  - 没起来且 8188 端口空闲 → 用 `E:\ComfyUI\.venv\Scripts\python.exe main.py --listen 127.0.0.1 --port 8188`
    拉起 ComfyUI，等最多 180 秒；
  - 端口已在监听但 `/system_stats` 未好 → 只等待，不重复拉第二个；
  - 起不来 → 报明确错误并指向 `E:\ComfyUI\logs\broker_autostart.log`。
- `_run_comfyui`、`load_model` 都改为调用它。
- 环境变量：`COMFYUI_ROOT` / `COMFYUI_PYTHON` / `COMFYUI_AUTOSTART=0` / `COMFYUI_START_TIMEOUT_SECONDS`。
- 页面 `GET /llm/model-options` 不再因 ComfyUI 没起把本机模型标不可用，只提示「生成时自动启动」；
  `creation_ai.local_model_block_reason()` 只拦「管家不在线 / GPU 让位」，不拦 ComfyUI 未启动。

### 2. 排查结果

- **Qwen-Image-Edit-2509 当前不可用**：20.4GB 单文件 safetensors。
  - 默认 DynamicVRAM：`KSampler#9: hostbuf_file_reader_read failed`；
  - `--disable-dynamic-vram`：加载阶段 Windows access violation，ComfyUI 直接崩；
  - 文件头/大偏移读取正常，判断为 ComfyUI 0.34 / comfy-aimdo 在 Windows 上处理超大 safetensors 的兼容问题。
- **FireRed-Image-Edit 1.1**：冒烟成功（local_model_runs 86，约 3 分 23 秒，
  `data/local-models/86/firered-image-edit.png`），但之后 ComfyUI 在卸载 GGUF 模型时
  `ComfyUI-GGUF unpatch_model` access violation 崩溃，已重新拉起。能用但不稳。
- broker 对 `HostBuffer.read_file_slice` / `hostbuf_file_reader_read` / `ConnectionResetError`
  增加中文错误说明。

## 验证

- `_ensure_comfyui` 单元模拟：无服务时启动一次、端口已在监听时不重复启动，均通过。
- API 已重建，broker 已重启；当前 ComfyUI 8188 正常、broker 上报 `comfyui.online=true`。
- 未做「真正停掉 ComfyUI 再让管家拉起」的实机测试（停止进程被权限分类器拦截）；
  逻辑用 mock 验证，建议下次重启电脑后第一次本机任务时观察。

## 建议

- 分镜图生产用云端 `cloud:ark-image`（已验证，S4 任务 120 一致性明显更好）。
- 本机要用就用 `firered-image-edit`，并接受「跑完可能崩 ComfyUI，需要重启」。
- Qwen-Image-Edit 等 ComfyUI / ComfyUI-GGUF 升级后再测；不要在生产链路上反复试。
