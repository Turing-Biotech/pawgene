# 犬知 DNA · PawGene 部署包

包内已完成编译，适合部署在域名根目录。保留同一层的 `vercel.json` 和 `public/`，直接部署整个解压目录。无需配置 Python、数据库、环境变量、API 地址或额外模型服务。

## 通过命令行部署

1. 在电脑安装 Node.js 22 或 24，将压缩包解压到新的空目录，例如 `pawgene-vercel`。
2. 在含有 `vercel.json` 的这一层打开终端，首次使用按提示登录。预览与正式发布可分别进行。

~~~bash
npx vercel@latest login
npx vercel@latest
~~~

验证预览地址后，在相同目录发布正式版。

~~~bash
npx vercel@latest --prod
~~~

若询问代码目录，选择 `./`，框架选 Other，构建命令留空，输出目录为 `public`。请使用新项目或检查旧项目中是否已配置额外的构建命令。CLI 的 `--prebuilt` 选项需要专用的 Build Output 目录，本包使用普通静态站点流程。

## 通过 Git 导入

把解压后的文件提交到独立的私有仓库，在 Vercel 的 Add New → Project 导入该仓库。根目录选仓库根，其他设置同上。保留全部模型分片及文件名，避免用 Git LFS 指针替代二进制。只上传 ZIP 文件或只上传 public 会丢失部署配置。

## 验收与排查

- 可先在解压目录用 `npx --yes serve@14 -s public` 本地预览，按终端显示的地址打开。请勿直接双击 HTML。
- 直接打开并刷新 /breeds/corgi、/report 和 /research，确认百科、模拟报告和研究图形均正常。检查 /credits 的照片来源。
- 访问 /identify，选择示例或本机照片后点击“开始识别”。第一次使用需要获取约 51 MB 权重和 15 MB WebAssembly 运行组件，浏览器可缓存版本化文件。识别失败时检查 /models/manifest.json、三片 .bin 和 /assets/ 下的 .wasm 是否可读，或换用支持 WebAssembly SIMD 的新版浏览器。低内存设备可能无法加载模型。
- 所有推理在用户浏览器的独立线程运行，照片不传到服务器。静态版使用打包时的百科、研究摘要和模拟报告，不含 FastAPI、SQLite 和外部 /api 接口。修改数据或代码后需重新打包并部署。
- 该包包含可下载的 TorchVision ResNet-50 ImageNet-1K V1 转换权重，适合研发演示。详情见 public/NOTICE.txt 与站内 /credits。对外发布前请核对图片、模型、数据许可和平台套餐适用条件。预测是外观分数，DNA 服务处于研发中，模拟报告不用于诊断、血统认证或育种。

[Vercel CLI 部署说明](https://vercel.com/docs/cli/deploy) · [站点配置](https://vercel.com/docs/project-configuration/vercel-json) · [单页路由](https://vercel.com/docs/frameworks/frontend/vite)
