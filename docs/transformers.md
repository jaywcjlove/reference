Transformers 备忘清单
===

[Hugging Face Transformers](https://huggingface.co/docs/transformers) 是用于加载、推理和微调预训练模型的 Python 库，本清单基于 v5，列出最常用的 API。PyTorch 的用法见 [PyTorch 备忘清单](./pytorch.md)
<!--rehype:style=padding-top: 12px;-->

入门
---

### 安装

```shell
$ pip install "transformers[torch]"
# 或使用 uv
$ uv pip install "transformers[torch]"
```

量化、数据集与评估所需的包

```shell
$ pip install bitsandbytes datasets evaluate
```

查看版本与环境信息

```shell
$ transformers version
$ transformers env
```

### 第一个例子

```python
from transformers import pipeline

pipe = pipeline("text-classification")
pipe("这个库很好用")
# [{'label': '...', 'score': 0.99}]
```

首次运行会从 Hub 下载模型，之后使用本地缓存

### 环境变量

变量 | 说明
:- | :-
`HF_HOME` | 缓存根目录，默认 `~/.cache/huggingface`
`HF_HUB_CACHE` | 模型与数据集的缓存目录
`HF_HUB_OFFLINE=1` | 离线模式，不访问 Hub
`HF_TOKEN` | 访问私有或受限模型的令牌
<!--rehype:className=left-align-->

### Auto 类
<!--rehype:wrap-class=col-span-2-->

类 | 用途
:- | :-
`AutoConfig` | 模型配置
`AutoTokenizer` | 文本分词器
`AutoImageProcessor` | 图像预处理
`AutoFeatureExtractor` | 音频特征提取
`AutoProcessor` | 多模态预处理
`AutoModel` | 不带任务头的模型，输出隐藏状态
`AutoModelForCausalLM` | 文本生成（GPT、Llama、Qwen）
`AutoModelForSeq2SeqLM` | 序列到序列（T5、BART）
`AutoModelForMaskedLM` | 掩码填充（BERT）
`AutoModelForSequenceClassification` | 文本分类
`AutoModelForTokenClassification` | 词元分类（NER）
`AutoModelForImageClassification` | 图像分类
`AutoModelForImageTextToText` | 图文输入，文本输出
`AutoModelForSpeechSeq2Seq` | 语音识别（Whisper）
<!--rehype:className=left-align-->

### 模型的保存与加载

```python
from transformers import AutoModel, AutoTokenizer

name = "google-bert/bert-base-chinese"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModel.from_pretrained(name)

# 保存到本地目录
model.save_pretrained("./my-model")
tokenizer.save_pretrained("./my-model")

# 从本地目录加载
AutoModel.from_pretrained("./my-model")
```

Pipeline
---

### 常用任务
<!--rehype:wrap-class=row-span-2-->

任务名 | 说明
:- | :-
`text-generation` | 文本生成
`text-classification` | 文本分类
`token-classification` | 命名实体识别
`zero-shot-classification` | 零样本分类
`fill-mask` | 掩码填充
`feature-extraction` | 特征提取
`document-question-answering` | 文档问答
`table-question-answering` | 表格问答
`image-classification` | 图像分类
`image-segmentation` | 图像分割
`object-detection` | 目标检测
`depth-estimation` | 深度估计
`image-text-to-text` | 图文对话
`automatic-speech-recognition` | 语音识别
`audio-classification` | 音频分类
`text-to-audio` | 语音合成
<!--rehype:className=left-align-->

### 指定模型与设备

```python
import torch
from transformers import pipeline

pipe = pipeline(
    "text-generation",
    model="Qwen/Qwen3-0.6B",
    dtype=torch.bfloat16,
    device_map="auto",
)
```

使用 `device=0` 指定第一块 GPU，`device="mps"` 使用 Apple 芯片

### 对话

```python
messages = [
    {"role": "system", "content": "你是一个助手"},
    {"role": "user", "content": "你好"},
]
out = pipe(messages, max_new_tokens=128)
print(out[0]["generated_text"][-1]["content"])
```

### 零样本分类

```python
pipe = pipeline("zero-shot-classification")
pipe(
    "这部手机续航很差",
    candidate_labels=["电池", "屏幕", "价格"],
)
```

### 批量推理

```python
texts = ["第一句", "第二句", "第三句"]

pipe = pipeline("text-classification", device=0)
for out in pipe(texts, batch_size=8):
    print(out)
```

### 语音识别
<!--rehype:wrap-class=col-span-2-->

```python
pipe = pipeline(
    "automatic-speech-recognition",
    model="openai/whisper-small",
)
pipe("audio.wav", return_timestamps=True)
```

读取音频文件需要系统中安装 `ffmpeg`

分词器
---

### 编码

```python
batch = tokenizer(
    ["短句", "一个更长的句子"],
    padding=True,         # 补齐到最长
    truncation=True,      # 超长截断
    max_length=128,
    return_tensors="pt",  # 返回 PyTorch 张量
)
batch["input_ids"].shape
```

### 解码

```python
ids = tokenizer("你好，世界")["input_ids"]

tokenizer.convert_ids_to_tokens(ids)
tokenizer.decode(ids)
tokenizer.decode(ids, skip_special_tokens=True)

# 解码一批
tokenizer.batch_decode(
    batch["input_ids"],
    skip_special_tokens=True,
)
```

### 返回字段

字段 | 说明
:- | :-
`input_ids` | 词元 id
`attention_mask` | `1` 为有效词元，`0` 为填充
`token_type_ids` | 区分句子对（BERT 类）
`offset_mapping` | 词元在原文中的位置
<!--rehype:className=left-align-->

`offset_mapping` 需要传入 `return_offsets_mapping=True`

### 对话模板
<!--rehype:wrap-class=col-span-2-->

```python
inputs = tokenizer.apply_chat_template(
    messages,
    add_generation_prompt=True,  # 追加助手回复的开头
    return_tensors="pt",
).to(model.device)

out = model.generate(**inputs, max_new_tokens=128)
prompt_len = inputs["input_ids"].shape[-1]
print(tokenizer.decode(out[0][prompt_len:], skip_special_tokens=True))
```

v5 默认返回字典，传入 `tokenize=False` 可查看拼接后的文本

### 添加词元

```python
n = tokenizer.add_tokens(["<新词>"])
tokenizer.add_special_tokens(
    {"pad_token": "[PAD]"}
)
# 词表变大后需调整嵌入层
model.resize_token_embeddings(len(tokenizer))
```

文本生成
---

### 完整示例
<!--rehype:wrap-class=col-span-2-->

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

name = "Qwen/Qwen3-0.6B"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(
    name, dtype="auto", device_map="auto"
)

inputs = tokenizer("人工智能是", return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=50)
print(tokenizer.decode(out[0], skip_special_tokens=True))
```

### 流式输出

```python
from transformers import TextStreamer

streamer = TextStreamer(
    tokenizer, skip_prompt=True
)
model.generate(
    **inputs,
    streamer=streamer,
    max_new_tokens=200,
)
```

在 Web 服务中使用 `TextIteratorStreamer`

### 生成参数
<!--rehype:wrap-class=col-span-2-->

参数 | 说明
:- | :-
`max_new_tokens` | 最多生成的词元数，不含提示词
`do_sample` | `True` 为采样，`False` 为贪心或束搜索
`temperature` | 越低越确定，需要 `do_sample=True`
`top_k` | 只从概率最高的 k 个词元中采样
`top_p` | 只从累计概率达到 p 的词元中采样
`num_beams` | 束搜索的束数
`repetition_penalty` | 大于 `1.0` 时抑制重复
`no_repeat_ngram_size` | 禁止重复的 n-gram 长度
`num_return_sequences` | 每个输入返回的结果数
`eos_token_id` | 遇到该词元时停止
<!--rehype:className=left-align-->

### 生成策略

```python
# 贪心搜索
model.generate(**inputs, do_sample=False)

# 采样
model.generate(
    **inputs, do_sample=True,
    temperature=0.7, top_p=0.9,
)

# 束搜索
model.generate(
    **inputs, num_beams=4, do_sample=False
)
```

加载与性能
---

### 精度与设备

```python
import torch

model = AutoModelForCausalLM.from_pretrained(
    name,
    dtype=torch.bfloat16,
    device_map="auto",
)
model.get_memory_footprint()  # 字节数
```

`dtype="auto"` 使用权重保存时的精度；`device_map` 需要 `accelerate`

### 4 位量化

```python
from transformers import BitsAndBytesConfig

config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
)
model = AutoModelForCausalLM.from_pretrained(
    name,
    quantization_config=config,
    device_map="auto",
)
```

### 注意力实现

```python
model = AutoModelForCausalLM.from_pretrained(
    name,
    attn_implementation="sdpa",
)
```

值 | 说明
:- | :-
`eager` | 手写实现，可返回注意力权重
`sdpa` | PyTorch 内置
`flash_attention_2` | 需安装 `flash-attn`
<!--rehype:className=left-align-->

### 直接前向计算
<!--rehype:wrap-class=col-span-2-->

```python
import torch
from transformers import AutoModelForSequenceClassification

name = "distilbert/distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModelForSequenceClassification.from_pretrained(name)

inputs = tokenizer("I love it", return_tensors="pt")
with torch.no_grad():
    logits = model(**inputs).logits
model.config.id2label[logits.argmax(-1).item()]  # 'POSITIVE'
```

### 编译加速

```python
model.forward = torch.compile(model.forward)
model.generate(
    **inputs,
    cache_implementation="static",
)
```

首次运行较慢，后续调用更快

微调
---

### 准备数据

```python
from datasets import load_dataset

ds = load_dataset("imdb")

def tokenize(batch):
    return tokenizer(
        batch["text"], truncation=True
    )

ds = ds.map(tokenize, batched=True)
```

### 训练参数
<!--rehype:wrap-class=col-span-2-->

```python
from transformers import TrainingArguments

args = TrainingArguments(
    output_dir="./out",
    learning_rate=2e-5,
    per_device_train_batch_size=16,
    num_train_epochs=3,
    weight_decay=0.01,
    eval_strategy="epoch",
    save_strategy="epoch",         # 须与 eval_strategy 一致
    load_best_model_at_end=True,
    bf16=True,                     # 需要硬件支持
)
```

### Trainer
<!--rehype:wrap-class=col-span-2-->

```python
from transformers import (
    AutoModelForSequenceClassification,
    DataCollatorWithPadding, Trainer,
)

model = AutoModelForSequenceClassification.from_pretrained(
    name, num_labels=2
)
trainer = Trainer(
    model=model,
    args=args,
    train_dataset=ds["train"],
    eval_dataset=ds["test"],
    processing_class=tokenizer,
    data_collator=DataCollatorWithPadding(tokenizer),
    compute_metrics=compute_metrics,
)
trainer.train()
trainer.evaluate()
trainer.save_model("./best")
```

### 评估指标

```python
import evaluate

metric = evaluate.load("accuracy")

def compute_metrics(pred):
    logits, labels = pred
    return metric.compute(
        predictions=logits.argmax(-1),
        references=labels,
    )
```

### 节省显存

参数 | 说明
:- | :-
`gradient_accumulation_steps` | 累积多步再更新
`gradient_checkpointing` | 用计算换显存
`bf16` / `fp16` | 混合精度训练
`per_device_train_batch_size` | 减小批大小
<!--rehype:className=left-align-->

### 断点续训

```python
# 从 output_dir 中最新的检查点继续
trainer.train(resume_from_checkpoint=True)

# 指定检查点
trainer.train(
    resume_from_checkpoint="./out/checkpoint-500"
)
```

### LoRA 微调

```python
from peft import LoraConfig, get_peft_model

config = LoraConfig(
    r=8, lora_alpha=16,
    lora_dropout=0.05,
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, config)
model.print_trainable_parameters()
```

需要 `pip install peft`

Hub 与命令行
---

### 登录与上传

```shell
$ hf auth login
```

```python
model.push_to_hub("用户名/my-model")
tokenizer.push_to_hub("用户名/my-model")
```

### 下载模型

```shell
# 下载整个仓库
$ hf download Qwen/Qwen3-0.6B
# 下载到指定目录
$ hf download Qwen/Qwen3-0.6B \
    --local-dir ./qwen
```

### transformers 命令

```shell
# 启动兼容 OpenAI 的服务
$ transformers serve
# 与运行中的服务对话
$ transformers chat Qwen/Qwen3-0.6B
```

需要 `pip install "transformers[serving]"`

另见
---

- [Transformers 官方文档](https://huggingface.co/docs/transformers) _(huggingface.co)_
- [Transformers 源码](https://github.com/huggingface/transformers) _(github.com)_
- [PyTorch 备忘清单](./pytorch.md)
