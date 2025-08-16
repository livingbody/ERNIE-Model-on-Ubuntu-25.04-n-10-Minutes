# 0. Hardware Introduction

I didn't have a computer for a long time, and the MacBook I had couldn't run anything. Seeing everyone else using them, I hurried home, dug out my old desktop computer, and started the installation.
This is a screenshot of the system after installing Ubuntu, with the configuration shown in the image, including an NVIDIA 3060 graphics card and 64GB of memory, which should be sufficient.

![](img/img1.png)

# 1. Environment Preparation

## 1.1 System Preparation
Without hesitation, I formatted Windows 11 directly and installed the latest version of Ubuntu 25.04 from a USB drive. Just installed it directly.
Kernel information is as follows:
```bash
(p3) livingbody@gaint:~$ uname -a
Linux gaint 6.14.0-23-generic #23-Ubuntu SMP PREEMPT_DYNAMIC Fri Jun 13 23:02:20 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
```

## 1.2 Conda Environment Preparation
- Download miniconda installation package

- Install miniconda Give execution permissions to the installation package, then install, commands as shown below:

```bash
chmod +x Downloads/Miniconda3-py39_4.9.2-Linux-x86_64.sh 
./Downloads/Miniconda3-py39_4.9.2-Linux-x86_64.sh 
```

## 1.3 Inference Environment Creation
- Python environment creation
```bash
conda create -n p3 python=3.12
conda activate p3
```
- GPU version paddlepaddle installation
```bash
python -m pip install paddlepaddle-gpu==3.1.0 -i https://www.paddlepaddle.org.cn/packages/stable/cu129/
python -c "import paddle;paddle.utils.run_check()"
```
![](https://ai-studio-static-online.cdn.bcebos.com/1fa0ce413367463d9e05953df0dd149bc82f14bd17a041d88623426b11aa724d)

This mode eliminates the tedious process of downloading and installing cuda and cudnn yourself. It's extremely recommended, and if your network speed is fast, installation can be completed in 1 minute.

- fastdeploy installation
bash
python -m pip install fastdeploy-gpu -i https://www.paddlepaddle.org.cn/packages/stable/fastdeploy-gpu-86_89
If prompted that there's no suitable package, you can open https://www.paddlepaddle.org.cn/packages/stable/fastdeploy-gpu-86_89 to download directly and force installation. Tested and works.

# 2. Model Download, Loading, Testing
## 2.1 Model Download, Loading
Execute the following command in the terminal to download and load the model

```bash
python -m fastdeploy.entrypoints.openai.api_server \
       --model baidu/ERNIE-4.5-0.3B-Paddle \
       --port 8180 \
       --metrics-port 8181 \
       --engine-worker-queue-port 8182 \
       --max-model-len 32768 \
       --max-num-seqs 32
```
![](https://ai-studio-static-online.cdn.bcebos.com/a0fee3e23c4c49ab890b107b5ff43f6a2f3ea2a372ae4abda51cdf7ad3dfc3c8)
The downloaded model is saved in the PaddlePaddle/ERNIE-4.5-0.3B-Paddle path:
```bash
(base) livingbody@gaint:~$ ls PaddlePaddle/ERNIE-4.5-0.3B-Paddle/ -la
Total 706276
drwxrwxr-x 3 livingbody livingbody      4096 Jul  6 16:04 .
drwxrwxr-x 3 livingbody livingbody      4096 Jul  6 16:39 ..
-rw-rw-r-- 1 livingbody livingbody     23133 Jul  6 16:04 added_tokens.json
-rw-rw-r-- 1 livingbody livingbody       556 Jul  6 16:04 config.json
-rw-rw-r-- 1 livingbody livingbody       125 Jul  6 16:04 generation_config.json
-rw-rw-r-- 1 livingbody livingbody     11366 Jul  6 16:04 LICENSE
-rw-rw-r-- 1 livingbody livingbody 721508576 Jul  6 16:04 model.safetensors
-rw------- 1 livingbody livingbody       658 Jul  6 16:04 .msc
-rw-rw-r-- 1 livingbody livingbody        67 Jul  6 16:18 .mv
-rw-rw-r-- 1 livingbody livingbody      7690 Jul  6 16:04 README.md
-rw-rw-r-- 1 livingbody livingbody     15404 Jul  6 16:04 special_tokens_map.json
drwxrwxr-x 2 livingbody livingbody      4096 Jul  6 16:04 ._tmp
-rw-rw-r-- 1 livingbody livingbody      1248 Jul  6 16:04 tokenizer_config.json
-rw-rw-r-- 1 livingbody livingbody   1614363 Jul  6 16:04 tokenizer.model
```
## 2.2 Model Invocation
After starting, the following connections are provided for invocation.
```bash
bash
INFO     2025-07-06 16:05:14,001 11789 engine.py[line:276] Worker processes are launched with 15.871807098388672 seconds.
INFO     2025-07-06 16:05:14,001 11789 api_server.py[line:91] Launching metrics service at http://0.0.0.0:8181/metrics
INFO     2025-07-06 16:05:14,002 11789 api_server.py[line:94] Launching chat completion service at http://0.0.0.0:8180/v1/chat/completions
INFO     2025-07-06 16:05:14,002 11789 api_server.py[line:97] Launching completion service at http://0.0.0.0:8180/v1/completions
```
Invoke through URL, no api_key required.

```bash
import openai
host = "0.0.0.0"
port = "8180"
client = openai.Client(base_url=f"http://{host}:{port}/v1", api_key="null")

response = client.chat.completions.create(
    model="null",
    messages=[
        {"role": "system", "content": "You are a very useful assistant."},
        {"role": "user", "content": "Please talk about the SUN"},
    ],
    stream=True,
)
for chunk in response:
    if chunk.choices[0].delta:
        print(chunk.choices[0].delta.content, end='')
print('\n')
```

# 3. Difficulty Summary
1. You really do need a graphics card, it's very difficult without one;
2. Using the official installation instructions, you can directly install cuda and cudnn through pip, saving a lot of trouble;
3. Using fastdeploy deployment is very effortless, even automatic model download is completed, tested speed is very fast, can max out network speed.