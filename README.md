# dsh-plugin-media-timeline · 本机出片

iLang DSH 工具包的官方插件，也能单独用。装上以后，对你的 DeepSeek Harness 说一句：

> 本机出片（后面跟你的一句话：这条片讲什么、给谁看）

它就在你这台电脑上出一条十几秒的竖版短片：人声、字卡、字幕按说出来的词切，每个文件带着请求和判决，系列文档过门禁。你看了说行，或给一句意见；你的话一字不改进记录，它按你的话提下一版，你点头才出。不要任何钥匙，不交给任何手，不发到任何平台。

## 怎么装

最短的路：装好 DeepSeek Harness（0.2.1-rc.5 及以上），侧栏「插件」→「添加插件」填 `dsh-plugin-media-timeline`，装好说一句「本机出片」加你的一句话。命令行：`dsh plugin --profile desktop add dsh-plugin-media-timeline`。

第一次用，它会先看引擎在不在：Python 3.12 以上、ffmpeg 和 ffprobe、引擎 ilang-media-timeline。缺什么它问你一句，你点头它装，只走官方源。字卡用 HTML 排要装 Playwright 的 Chromium，不装就用 Pillow 画，两种都合格，记录里写用的哪个。

装了 iLang DSH 工具包（https://dsh.ilang.guide/ ）的工作区多一份记忆交接，窗口关了进度还在；没装也能走，不用先去装。

## 口令

- 「本机出片」加一句话：全程只问你这一件事。
- 看了成片说「行」，或给一句意见：你的话原样进判词；有意见它按你的话提下一版，你说「出」才渲染。

## 它出来的东西

- `series/<ID>/v1-cut.mp4`：1080×1920、H.264、AAC 的竖版短片，字幕逐字点亮。
- 每个镜头和成片都带着自己的请求行和判断块（媒体链 1.2）：PNG 写在图片里，mp3 与 mp4 写在同名 .xmp 边车里。
- `series/<ID>/<ID>.ilang.md`：系列文档，每一版的请求、判断、交付、你的判词；过正典校验器和数据集门禁。
- `proposals/<ID>/v2.ilang.md`：你给意见后引擎提的下一版蓝图；`dna3_lessons.jsonl`：一句话一条的教训账，同一个逻辑错误不重犯。
- `review/<ID>/v1-sheet.png`：接触表，按说出来的词抽帧拼成一张图，标着时码和正在说的词，一眼看完整条片再下判词。
- 片里说到或显示的每个数字，系列文档里都有一行写着它出自哪里；第一个字一秒内说出；中文里的英文词可以写成 `{{iLang|爱浪}}`，字幕显示 iLang，声音读爱浪。
- 字卡和字幕的字必须整个落在画面安全区内（画面边缘 6% 以内）；出框就拒绝出这张图，不缩字、不裁、不截断，改短文案或把 rsl 改大再出；`render_v1.json` 里的 `visible` 写着字幕按哪个字体文件量的、最多几行。

## 声音

零钥匙走 edge-tts；断网时引擎自动换成合成音轨，记录里写明不是人声，联网后再出一版即可。环境变量里有腾讯云（TENCENTCLOUD_SECRET_ID / TENCENTCLOUD_SECRET_KEY）或 OpenAI（OPENAI_API_KEY）的钥匙时，引擎自动先用那家（腾讯在前）并写进记录；钥匙只读环境变量，不问你要，不写进任何文件；那家不通自动降回 edge-tts，记录里也写明。

## 三条边界

- 引擎算的判断块、你的判词、文件里的链，没有一样是手写或改过的。
- 合成音不说成人声，未签名的边车不说成签名，没过门禁不说过了。
- 不发到任何平台，不交给 Grok Bot 或 Muse（那是「出片」那本书的路）。

## 它做了什么

- 注册一个技能 `benji-chupian`：说「本机出片」时模型自己加载。
- 注册一个工具 `benji_chupian_book`：取随插件带的工程书 DSH-BENJI-CHUPIAN。书比一次工具结果能装的长，所以一次取一段：先看目录，再按段取。
- 书随包带，不联网取书；插件本身没有任何网络请求，不收集任何东西，不带你的钥匙，不改你的记忆。渲染是引擎在你电脑上做的。

## 引擎

ilang-media-timeline：https://github.com/ilang-ai/ilang-media-timeline （MIT，DOI 10.5281/zenodo.24807369）。干净房间，没有拷、移植或引用任何第三方视频编译器。

## 许可

MIT。随带的那本书 DSH-BENJI-CHUPIAN 同样 MIT。
