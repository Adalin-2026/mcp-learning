# L4: MCP Server

## Goal
把 L3 中的两个工具（search_papers、extract_info）放进一个 MCP server 中，让 MCP client 可以通过协议调用它们，而不是只能在 notebook 里直接调用。

## The file: research_server.py
- 导入：`arxiv` 负责搜索，`FastMCP` 负责创建 MCP server。
- `PAPER_DIR = "papers"`：保存数据的文件夹，和 L3 相同。
- `mcp = FastMCP("research")`：创建 server，"research" 是 client 看到的服务名。

## The two tools
- `search_papers(topic, max_results=5)`：
  - 用 arXiv 搜索 topic，按相关性排序。
  - 在 `papers/<topic>/papers_info.json` 中保存每篇论文的标题、作者、摘要、PDF 链接和日期。
  - 返回论文 ID 列表。
- `extract_info(paper_id)`：
  - 遍历 `papers/` 下每个子文件夹的 `papers_info.json`，找到该 ID。
  - 找到则返回 JSON 字符串；找不到则返回一句提示。

这两个函数的逻辑和 L3 基本一样，主要区别在于装饰器和保存路径的写法。

## What `@mcp.tool()` does
- 把普通函数注册为 MCP tool。
- 函数名成为工具名，参数名和类型成为输入参数，docstring 成为工具的描述。
- client 和模型都会读取这些信息，所以 docstring 的内容会影响工具如何被使用。

## Startup: stdio transport
- `if __name__ == "__main__":` 只在直接运行文件时执行。
- `mcp.run(transport="stdio")` 表示 server 通过标准输入输出与 client 通信。
- 直接运行这个文件时它会等待 client 连接，不会显示输出，这是正常的。

## Differences from L3
- L3：工具是 notebook 中的普通 Python 函数，由 `execute_tool` 直接调用。
- L4：工具是 server 上注册的 MCP tools，由 client 通过协议发起调用。
- 工具的核心逻辑没有改变，改变的是工具的注册和调用方式。

## Why there is no LLM API here
- `research_server.py` 只负责搜索和读写文件，没有调用任何 LLM。
- LLM 在 L5 的 client 中出现，那时 provider 和 API key 才会用到。

## Still unclear
- client 如何知道 server 提供了哪些工具？（留到 L5 验证）
- 为什么 stdio 下 server 不能直接 print 调试信息？（待确认）

## Next step
- L5：编写 MCP client，连接这个 server，并让 LLM 决定调用哪个工具。