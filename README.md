# Suzuki 的博客（GitHub 只读镜像）

Suzuki 的个人博客只读镜像，单文件静态站：`index.html` 一个文件包含全部内容
（博客文章、28 个模块、254 个知识点、77 道真题、14 张项目卡、附录索引），无需构建、无需服务器。

- 博客：首页、文章列表、分类/标签、关于；专栏：Framework 面试学习
- 精简版闪卡背诵、全面版讲解、详解版（主站生成后同步）
- 搜索、随机抽题、真题题库、项目经验库、面试模拟记录
- 深色 / 浅色切换；打勾进度、模拟记录存在浏览器 localStorage 里
- 注册/登录、在线编辑在主站（Muse），本镜像只读

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `android-framework-notes`）
2. 把本目录的 `index.html` 上传到仓库根目录
3. 仓库 Settings → Pages → Source 选 `main` 分支根目录，保存
4. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

本地直接双击 `index.html` 也能打开学习（进度存在该浏览器里）。
