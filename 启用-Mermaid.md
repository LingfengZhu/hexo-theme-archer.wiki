[Mermaid](https://github.com/mermaid-js/mermaid) 是一款基于 JavaScript 的流程图和图表工具，它使用 Markdown 定义并渲染各种图表，帮助构建软件工程或各类技术文档。

为了启用 Mermaid，您需要首先在 Hexo 根目录下安装 [hexo-filter-mermaid-diagrams](https://github.com/webappdevelp/hexo-filter-mermaid-diagrams) 依赖：
```shell
npm install hexo-filter-mermaid-diagrams --save
```

然后在 Archer 主题目录下的 `_config.yml` 设置以启用 Mermaid：
```yml
mermaid:
  enable: true
  version: 8.11.0
  theme: dark
```

最后，您需要在 `themes/next/layout/layout.ejs` 文件中，添加 mermaid 相关内容：(在与 `<!-- busuanzi  -->`、`<!-- CNZZ  -->` 等并列的位置)
```ejs
    <!-- mermaid -->
    <% if (is_post() && theme.mermaid.enable) { %>
        <script src='https://cdn.jsdelivr.net/npm/mermaid@<%= theme.mermaid.version %>/dist/mermaid.min.js'></script>
        <script>
            if (window.mermaid) {
                    mermaid.initialize({ theme: '<%= theme.mermaid.theme %>' });
                }
        </script>
    <% } %>
```

测试 Mermaid 是否启用成功，您可以在任意文章中添加下面的内容：
```
    ``` mermaid
    graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
    ```
```
> ❗️❗️❗️ 注意：如果您需要使用类图，请编辑您 Hexo 根目录下的 _config.yml 文件，设置 external_link: false。请确保这个设置对您原来的页面功能没有影响，这是 Hexo 本身的 bug。