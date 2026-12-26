# --tencent-captcha

关键词 / Keywords：腾讯验证码 · 腾讯云验证码 · TCaptcha · Tencent Captcha · 图标点选 · 文字点选 · 六宫格 · 语义点选 · icon click · word click · six-grid click · click captcha · PoW · TDC · 纯算 · pure Python · ONNX · Chinese-CLIP

tencent-captcha本地纯算，可过六图/无感/滑块，图标点选/旋转/点击元素/点击速度最快/等均可适配，python编写，同时包含go版本可打包为32位dll供部分特殊客户使用。

协议层：纯 Python 链路
还原腾讯验证码的 prehandle → 取图 → PoW → 构造答案 / collect → verify → ticket 全链路，纯 Python 发起，不跑浏览器。
PoW、一次性 sess、答案顺序、环境字段与请求头对齐；按错误码区分答案错误、会话复用、HTTP 指纹与信任分拒绝。

联系定制可适配任意aid进行使用

QQ：523241596
VX:Ccccc_000_

添加时请备注来自GitHub
