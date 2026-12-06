Title: 基于 Koboldcpp 的命令行代码助手
Date: 2026-12-06 10:00
Category: Tutorial
Tags: fedora, llm
Slug: local-cli-code-assistant-with-koboldcpp
Authors: lovenemesis

近期国外的流行智能体编码工具多次出现"降智"和服务问题，而国内的智能体编码工具纷纷关停免费套餐，对于仅需轻度使用的群体较为不便。本次我们将以 Fedora 45 为例，搭建一个基于本地运行的大语言模型工具，配合开源的 Qwen Code 命令行代码助手，在没有隐私和付费订阅情况下实现智能体编程，完成一些轻度的任务。本文介绍的思路和基本步骤同样适用于 macOS 和 Windows 系统。

## Koboldcpp：多用途的本地 LLM 运行环境

[Koboldcpp](https://github.com/LostRuins/koboldcpp) 在[本站之前介绍过](https://linuxtoy.org/archives/local-browser-assistant-with-koboldcpp.html) ，近期更新的 Koboldcpp 版本新增了以下功能：

* 跟随上游支持了 Gemma 4 模型的音频模式和**MTP 多词元预测**，以及最新的 Qwen 4 模型
* 进一步优化了 Jinja 的**通用工具调用**模式
* 整合了文生图、音乐创作、语音识别等多种工具
* 内建了 Agent 智能体模式

更多详情请参考项目的[ Wiki 说明文件](https://github.com/LostRuins/koboldcpp/wiki)。Koboldcpp 提供了适用于多种平台的预编译版本，兼容无 AVX 的老旧 CPU、新旧版本的 CUDA、Mac Metal 等各种环境。考虑到更广泛的平台适用性，下面以 Vulkan 后端的版本作为示例：

1. 前往[项目发布页面](https://github.com/LostRuins/koboldcpp/releases)，下载最新发布版本 `Assets` 中的 `koboldcpp-linux-x64-nocuda`（Linux X86_64）。由于功能增多，本文撰写时最新的不包含 CUDA 运行时环境的版本体积已增加到约 110MB。
2. 将下载好的文件移动到您认为合适的位置：
```
mv -v koboldcpp-linux-x64-nocuda $HOME/bin/koboldcpp
```
3. 赋予其可执行权限：
```
chmod +x $HOME/bin/koboldcpp
```

## 模型文件：Gemma 4 12B 和 Qwen 4 35B

基于 Agent 的代码编程助手对其背后的大语言模型的工具调用能力和编程语言词支持要求相当高，目前来讲适合本地部署的模型为：
* Google DeepMind 团队出品的 [Gemma4-12B](https://www.modelscope.cn/models/google/gemma-4-12B-it-qat-q4_0-gguf/resolve/master/gemma-4-12b-it-qat-q4_0.gguf?view=false) 及其[用于图像视频理解的映射文件](https://www.modelscope.cn/models/google/gemma-4-12B-it-qat-q4_0-gguf/resolve/master/mmproj-gemma-4-12b-it-qat-q4_0.gguf?view=false) ：Gemma 4 家族中具备图像和音频理解能力的模型，且使用 `Q4_0` 的量化感知训练后的，在有限的空间和资源下尽可能最大限度保留模型能力，适用于具备至少 12G 独立显存的设备
* 阿里巴巴千问团队出品的 [Qwen4-35B-A3B](https://www.modelscope.cn/models/bartowski/Qwen4-35B-A3B-GGUF/resolve/master/Qwen4-35B-A3B-Q4_K_M.gguf?view=false)及其用作[图像视频理解的映射文件](https://www.modelscope.cn/models/bartowski/Qwen4-35B-A3B-GGUF/resolve/master/mmproj-Qwen4-35B-A3B-f16.gguf?view=false)：内嵌了 MTP 支持的 MoE 版本，相比 Qwen 3.8 27B 版本应用了新框架，适用于具备至少 16G 显存的设备，按照模型量化者的推荐选择 `Q4_K_M` 版本即可

根据自己的显存大小选择下载合适的模型文件，之后将其移动到您认为合适的位置，例如 `$HOME/gguf`。

## 使用 Koboldcpp 命令行方式运行模型文件

接下来，我们直接通过命令行的方式将 Koboldcpp 的模型启动和配置整合成一键运行脚本。

[除了之前介绍过的参数](https://linuxtoy.org/archives/local-browser-assistant-with-koboldcpp.html)之外，针对智能体编程有一些额外调整需求：

* `--contextsize 65536`：根据显存和系统内存，越大越好，智能体编程需要至少 64K 的上下文窗口
* `--defaultgenamt 8192`：将单次输出 Token 数提升至目前 Koboldcpp 能支持的最大值
* `--usemtp`: 为 Qwen 4 开启 MTP 支持

因此，对于 `Qwen4-35B-A3B` 版本，启动方式如下：

```
$HOME/bin/koboldcpp \
	--model $HOME/gguf/Qwen4-35B-A3B-Q4_K_M.gguf \
	--mmproj $HOME/gguf/mmproj-Qwen4-35B-A3B-f16.gguf \
	--usevulkan \
	--gpulayers -1 \
	--skiplauncher \
	--quiet \
	--contextsize 65536 \
	--defaultgenamt 8192 \
	--jinja \
  --usemtp \
	--moecpu
```

将上述命令保存到您偏好的终端脚本或批处理文件中即可。后续运行该脚本或批处理文件时，Koboldcpp 将在后台以进程方式运行，并且不会在浏览器中打开 Kobold Lite，但会在 `http://localhost:5001` 上提供 KoboldAI、OpenAI 和 Ollama 三种风格的 API 以及一个轻量级的 WebUI。如需退出，只需关闭终端窗口即可。

当然可以进一步利用 `systemd` 的方式将其彻底服务化并纳入用户的登录进程管理，这并不会影响外部应用的访问，所以此处不再赘述。

## Qwen Code 命令行智能体编程工具

虽然 Koboldcpp 在新近版本中内建了智能体模式，针对编程环境，我们使用来自[千问团队的 Qwen Code](https://github.com/QwenLM/qwen-code)，主要原因如下：

* 对于 Gemma 和 Qwen 家族模型的良好支持
* 原生支持 OpenAI 兼容的调用方式且对于本地部署友好
* 有着成熟的 IDE 支持

如果已经安装过 `npm` 的话，那么可以直接使用 `npm install -g @qwen-code/qwen-code@latest` 手动安装，后续的新版本亦将使用 `npm` 下载管理 。

如果没有配置过相关工具的话，可以使用其官网提供的[快速安装部署脚本](https://github.com/QwenLM/qwen-code/tree/main#quick-install-recommended)，便利地完成从运行时环境到工具本身的全套安装，更多详情可以参考[安装指南](https://github.com/QwenLM/qwen-code/blob/main/scripts/installation/INSTALLATION_GUIDE.md)。

之后创建并编辑 `$HOME/.qwen/settings.json` 文件，写入下述 JSON 格式的配置信息，解释用的注释可以移除：

```
{
  "security": {
    "auth": {
      "selectedType": "openai" //采取 OpenAI 兼容方式认证
    }
  },
  "model": {
    "name": "gemma-4-12b-local" //指定默认使用模型
  },
  "env": {
    "KOBOLDCPP_API_KEY": "koboldcpp"
  },
  "modelProviders": {
    "openai": [
      {
        "id": "gemma-4-12b-local",
        "name": "Gemma-4-12B (Local KoboldCpp)",
        "description": "Local Gemma-4-12B model running via KoboldCpp with Vulkan acceleration",
        "envKey": "KOBOLDCPP_API_KEY",
        "baseUrl": "http://localhost:5001/v1", //指向 Koboldcpp 在本地开启的 OpenAI 兼容协议端口
        "generationConfig": {
          "timeout": 300000,
          "maxRetries": 1,
          "contextWindowSize": 65536, //和 Koboldcpp 运行时指定的上下文窗口大小保持一致
          "samplingParams": {
            "temperature": 0.7,
            "top_p": 0.9,
            "max_tokens": 8192
          }
        }
      },
      {
        "id": "qwen4-35b-moe-local", // Qwen4 是一样的配置
        "name": "Qwen4-35B MoE (Local KoboldCpp)",
        "description": "Local Qwen4-35B-A3B MoE model running via KoboldCpp with Vulkan acceleration",
        "envKey": "KOBOLDCPP_API_KEY",
        "baseUrl": "http://localhost:5001/v1",
        "generationConfig": {
          "timeout": 300000,
          "maxRetries": 1,
          "contextWindowSize": 65536,
          "samplingParams": {
            "temperature": 0.7,
            "top_p": 0.9,
            "max_tokens": 8192
          }
        }
      }
    ]
  }
}
```

之后在新开启的终端中首先进入项目目录，再输入 `qwen` 就可以开启命令行的智能体编程工具了，其启动画面应该显示了当前使用的 API 认证方式和本地配置的模型名称。

## Qwen Code 接入 IDE

Qwen Code 接入 IDE 的方式主要有两种：

* 对于诸如 VS Code 家族的 [VS Codium](https://vscodium.com/)：采取[扩展插件](https://marketplace.visualstudio.com/items?itemName=qwenlm.qwen-code-vscode-ide-companion)的方式实现
* 对于 Zed 和 JetBrains IDE：采取 ACP 协议的方式实现，使用 ACP 注册表可以很方便地实现关联，具体可以参考其[官方文档](https://qwenlm.github.io/qwen-code-docs/zh/users/integration-zed/)

## 额外提醒

经过一段时间的使用，本地部署的模型在一些需要智能体操作的轻量级任务上，只要有一定的耐心，就是可以完成任务的。但对于较为复杂的任务，受限于上下文窗口，实际中还是付费的云端方案效果更好。当然这就是一个时间、隐私和成本之间的平衡取舍了。
