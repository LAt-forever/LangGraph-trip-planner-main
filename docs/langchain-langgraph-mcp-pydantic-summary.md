# 项目中 LangChain、LangGraph、MCP、Pydantic 的用法总结

本文不是泛泛而谈的概念笔记，而是结合这个项目的真实代码来说明：

- `LangChain` 在这里负责什么
- `LangGraph` 在这里负责什么
- `MCP` 是怎么接进来的
- `Pydantic` 分别在哪些层起作用

适合你在二次开发、面试复盘、或者给别人讲这个项目时直接使用。

## 1. 先看整体架构

这个项目的后端主链路可以概括成下面这条线：

```text
FastAPI 接口
-> Pydantic 校验请求
-> LangGraph 工作流编排
-> 多个 LangChain Agent 分步骤执行
-> Agent 调用 MCP 工具（高德地图）
-> 返回字符串 / JSON
-> Pydantic 结构化输出
-> FastAPI response_model 返回给前端
```

更具体一点：

```text
/api/trip/plan
-> backend/app/api/routes/trip.py
-> TripPlannerWorkflow.plan_trip()
-> StateGraph:
   search_attractions
   -> check_weather
   -> find_hotels
   -> plan_itinerary
   -> END
-> 各节点内部调用 LangChain Agent
-> Agent 再调用 AMap MCP 工具
-> 最后拼出 TripPlan
```

## 2. 这个项目里四者的职责分工

可以把四者理解成四层：

| 技术 | 在本项目中的定位 | 关键文件 |
| --- | --- | --- |
| LangChain | 管模型、管工具、管 Agent 调用 | `backend/app/services/llm_service.py` `backend/app/agents/langgraph_agents.py` `backend/app/tools/amap_mcp_tools.py` |
| LangGraph | 管“流程”和“状态”，决定先做什么再做什么 | `backend/app/workflows/trip_planner_graph.py` `backend/app/workflows/trip_planner_state.py` |
| MCP | 作为外部工具协议，把高德地图能力变成可调用工具 | `backend/app/tools/amap_mcp_tools.py` `backend/app/services/amap_service.py` |
| Pydantic | 管配置、请求体、响应体、嵌套数据结构、工具参数结构 | `backend/app/config.py` `backend/app/models/schemas.py` `backend/app/api/routes/poi.py` `backend/app/tools/amap_mcp_tools.py` |

一句话理解：

- `LangChain` 是“怎么和模型、工具打交道”
- `LangGraph` 是“这些步骤怎么串起来”
- `MCP` 是“工具能力从哪里来”
- `Pydantic` 是“输入输出长什么样，怎么校验”

## 3. 依赖版本

`backend/requirements.txt` 里和本文最相关的版本如下：

| 包 | 版本 |
| --- | --- |
| `langchain` | `1.2.0` |
| `langchain-core` | `1.2.15` |
| `langchain-openai` | `1.1.10` |
| `langchain-mcp-adapters` | `0.2.1` |
| `langgraph` | `1.0.2` |
| `mcp` | `1.26.0` |
| `pydantic` | `2.12.5` |
| `pydantic-settings` | `2.13.1` |

这说明项目是比较新的 `LangChain 1.x + LangGraph 1.x + Pydantic 2.x` 体系，不是早期那种旧 API 风格。

## 4. LangChain 在本项目中的用法

## 4.1 LLM 封装：`ChatOpenAI`

文件：

- `backend/app/services/llm_service.py`

这里做的事很直接：

- 用 `langchain_openai.ChatOpenAI` 创建模型实例
- 用单例缓存 `_llm_instance` 避免重复初始化
- 通过环境变量控制模型、网关地址和 API Key

这个项目里的关键环境变量名是：

- `LLM_API_KEY`
- `LLM_BASE_URL`
- `LLM_MODEL_ID`

这意味着这里虽然用的是 `ChatOpenAI` 类，但实际上并不一定只连 OpenAI 官方接口，也可以走兼容 OpenAI 协议的提供商，比如当前默认就是 DeepSeek 风格的兼容接口。

你可以把这里理解成：

- `LangChain` 统一了模型调用接口
- `base_url` 让项目能接兼容 OpenAI 协议的不同供应商
- 后续 Agent、Graph 都不需要关心底层是哪家模型

## 4.2 Agent 创建：`create_agent(...)`

文件：

- `backend/app/agents/langgraph_agents.py`

这里为 4 类职责创建了 4 个 Agent：

- 景点搜索 Agent
- 天气查询 Agent
- 酒店搜索 Agent
- 行程规划 Agent

每个 Agent 都是通过 `create_agent(model=..., tools=..., system_prompt=...)` 创建的。

这个项目里，LangChain Agent 的核心做法是：

- 给每个 Agent 一段强约束系统提示词
- 给前 3 个 Agent 注入 MCP 工具
- 让 Agent 自己决定何时调用工具
- 再从返回的 `messages` 中提取最后的 AI 输出

这里有一个很重要的项目内设计点：

- `attraction_agent`、`weather_agent`、`hotel_agent` 都有工具
- `planner_agent` 是 `create_planner_agent([])`，也就是不带外部工具

说明这个项目把职责切得很清楚：

- 搜索类 Agent 负责“查数据”
- 规划类 Agent 负责“整合数据并输出 JSON 行程”

这是一种很常见也很实用的多 Agent 拆分方式。

## 4.3 Tool 抽象：`BaseTool`、`StructuredTool`、`@tool`

文件：

- `backend/app/tools/amap_mcp_tools.py`
- `backend/app/services/amap_service.py`

LangChain 在这个项目里不仅管模型，也管工具。

这里的工具来源有两类：

1. 从 MCP 服务动态加载出来的工具
2. 当 MCP 不可用时，本地定义的 mock 工具

mock 工具使用了：

- `@tool(...)`
- `args_schema=SearchInput / WeatherInput`

这说明项目已经用了 LangChain 的“结构化工具”思路：

- 工具有名字
- 工具有描述
- 工具参数可以由 Pydantic 模型约束
- Agent 更容易学会正确调用

`backend/app/services/amap_service.py` 里又进一步使用了：

- `tool.invoke(arguments)`

这说明工具不只是给 Agent 调，服务层也可以直接调用同一套 LangChain Tool 对象。

## 4.4 LangChain 在这个项目里你需要掌握的知识点

建议重点掌握下面这些概念：

- `ChatOpenAI` 是模型适配层，不一定只能连 OpenAI 官方
- `create_agent` 是快速创建带工具 Agent 的方式
- Agent 返回结果常常不是单纯字符串，而是包含 `messages` 的结构
- `BaseTool` / `StructuredTool` 是工具抽象
- `@tool` 可以把普通函数注册成 LangChain 工具
- `args_schema` 可以让工具参数变成结构化输入
- `tool.invoke(...)` 是工具直接调用方式

## 4.5 本项目里与 LangChain 相关的现实注意点

- `llm_service.py` 读取的是 `LLM_*` 环境变量。
- `config.py` 里同时保留了 `openai_*` 配置字段和 `langchain_*` 追踪配置。
- `validate_config()` 会优先检查 `LLM_API_KEY`，同时兼容 `OPENAI_API_KEY`。

这说明配置层有一点“历史兼容痕迹”，阅读时要分清：

- 真正用于模型初始化的是 `LLM_API_KEY / LLM_BASE_URL / LLM_MODEL_ID`
- `openai_*` 更像保留字段或兼容字段

## 5. LangGraph 在本项目中的用法

## 5.1 状态定义：`TripPlannerState`

文件：

- `backend/app/workflows/trip_planner_state.py`

这里没有用 Pydantic 定义 Graph State，而是用了 `TypedDict`：

- `request`
- `user_input`
- `attractions`
- `weather_info`
- `hotels`
- `messages`
- `trip_plan`
- `error`
- `current_step`

最关键的两处是：

- `messages: Annotated[List[Dict], add_messages]`
- `current_step: Annotated[str, update_step]`

这体现了 LangGraph 的一个核心思想：

- 状态不是简单“覆盖”
- 某些字段需要定义合并策略

其中：

- `add_messages` 表示消息列表按追加合并
- `update_step` 表示步骤字段每次直接取新值

所以这里要掌握的知识点不是“State 就是个字典”，而是：

- `LangGraph State = 数据结构 + 字段级更新规则`

## 5.2 工作流定义：`StateGraph`

文件：

- `backend/app/workflows/trip_planner_graph.py`

项目里最核心的 LangGraph 代码就是：

- `workflow = StateGraph(TripPlannerState)`
- `add_node(...)`
- `set_entry_point(...)`
- `add_edge(...)`
- `add_conditional_edges(...)`
- `compile()`

节点设计如下：

- `search_attractions`
- `check_weather`
- `find_hotels`
- `plan_itinerary`
- `handle_error`

主流程是线性的：

```text
search_attractions
-> check_weather
-> find_hotels
-> plan_itinerary
-> END
```

同时每一步都加了条件边：

- 没报错就继续
- 有报错就走 `handle_error`

这说明项目把 LangGraph 当成了“可恢复的状态机”，而不是单纯把几个函数顺序调用。

## 5.3 节点函数的写法

每个节点函数都遵循 LangGraph 的典型模式：

- 读取当前 `state`
- 调用某个 Agent
- 解析 Agent 输出
- 返回一个“部分状态更新 dict”

例如：

- `_search_attractions()` 返回 `attractions` 和 `messages`
- `_check_weather()` 返回 `weather_info` 和 `messages`
- `_find_hotels()` 返回 `hotels` 和 `messages`
- `_plan_itinerary()` 返回 `trip_plan` 和 `messages`

这说明一个非常重要的 LangGraph 知识点：

- 节点函数不需要手动构造完整状态
- 只需要返回需要更新的部分
- LangGraph 会按 State 定义的规则把它们合并回去

## 5.4 Graph 和 Agent 的关系

这项目里 `LangGraph` 和 `LangChain Agent` 的分工很清晰：

- `LangGraph` 决定顺序和容错
- `LangChain Agent` 负责每一步内部的推理与工具调用

也就是说：

- `LangGraph` 解决“流程编排”
- `LangChain` 解决“节点内部智能行为”

这是理解这类项目最关键的一层。

## 5.5 输出解析也是工作流的一部分

在 `trip_planner_graph.py` 中，你会看到：

- `_extract_agent_output()`
- `_extract_json()`
- `_parse_attractions()`
- `_parse_weather()`
- `_parse_hotels()`
- `_parse_trip_plan()`

这说明这个项目的节点不是“工具调用完直接得到强类型对象”，而是：

- Agent 先输出文本或 JSON 字符串
- 再由工作流层负责抽取 JSON
- 最后再转成 Pydantic 模型

这也是很多 LLM 项目的现实写法。

## 5.6 错误兜底：`handle_error` 与 fallback plan

项目并不是一报错就直接中断，而是：

- Graph 检查 `state.error`
- 进入 `handle_error`
- 调用 `_create_fallback_plan()`

这说明 LangGraph 在项目里不仅是“调度器”，还是：

- 失败恢复策略承载层
- 降级输出承载层

## 5.7 LangGraph 在这个项目里你需要掌握的知识点

- `StateGraph` 是用来描述状态流转的
- 节点函数返回的是“状态增量”
- `Annotated[..., add_messages]` 是 LangGraph 很典型的消息合并写法
- `add_conditional_edges` 适合做错误分支或路由判断
- `compile()` 后得到真正可执行图
- `graph.invoke(initial_state)` 才是运行时入口

## 5.8 这个项目的 LangGraph 风格有什么特点

它不是那种特别复杂的“动态多代理协商图”，而是更偏工程实用型：

- 图结构固定
- 节点职责明确
- 每个节点内部调用一个专门 Agent
- 遇错直接走兜底

所以这个项目非常适合学习 LangGraph 的第一阶段：

- 怎么建图
- 怎么定义状态
- 怎么做错误分支
- 怎么把 Agent 嵌进图里

## 6. MCP 在本项目中的用法

## 6.1 MCP 的角色

这个项目里的 MCP 不是自己实现协议栈，而是站在应用侧使用 MCP：

- 通过 `langchain-mcp-adapters` 加载外部 MCP Server 的工具
- MCP Server 是 `amap-mcp-server`
- 这些工具最终被包装成 LangChain Tool 给 Agent 使用

换句话说，这个项目里：

- MCP 是工具提供协议
- LangChain 是工具消费框架

## 6.2 MCP 工具加载流程

文件：

- `backend/app/tools/amap_mcp_tools.py`

关键流程是：

1. 准备连接配置 `connection`
2. 指定启动命令 `uvx amap-mcp-server`
3. 使用 `stdio` 传输
4. 通过环境变量把高德 Key 传给 MCP Server
5. 调用 `load_mcp_tools(...)`
6. 获得一组 LangChain `BaseTool`

核心连接配置可以概括成：

```python
connection = {
    "command": "uvx",
    "args": ["amap-mcp-server"],
    "transport": "stdio",
    "env": {"AMAP_MAPS_API_KEY": settings.amap_api_key},
}
```

这里有一个很重要的项目细节：

- 应用配置里用的是 `AMAP_API_KEY`
- 真正传给 MCP Server 时变成 `AMAP_MAPS_API_KEY`

所以不要把这两个变量名混淆。

## 6.3 为什么这里要做异步工具包装

`amap_mcp_tools.py` 中有一个很值得学习的函数：

- `wrap_async_tools(tools)`

原因是：

- 某些 MCP 工具只有异步 `_arun`
- 但项目某些地方希望同步调用工具
- `StructuredTool._run` 某些情况下会抛 `NotImplementedError`

所以项目做了一层适配：

- 如果工具只有异步实现
- 就生成一个同步包装器
- 内部借助 `nest_asyncio` 和 `asyncio.run(...)` 调 `_arun(...)`

这个点非常工程化，也很重要，因为现实项目里“工具异步/同步不一致”很常见。

## 6.4 MCP 工具缓存与降级策略

项目不是每次都重新连 MCP Server，而是做了缓存：

- `_cached_tools`
- `get_cached_amap_tools()`

降级顺序是：

1. 优先加载真实 MCP 工具
2. 失败后加载主要工具集合
3. 再失败就使用本地 mock 工具

也就是：

```text
真实 MCP 工具
-> essential tools
-> mock tools
```

这让项目在开发环境、离线环境、或外部服务异常时仍然能跑通主流程。

## 6.5 mock 工具如何模拟 MCP 行为

文件同样在：

- `backend/app/tools/amap_mcp_tools.py`

这里定义了本地工具：

- `maps_text_search`
- `maps_weather`
- `maps_hotel_search`

它们的特点是：

- 用 `@tool` 注册
- 入参用 `SearchInput` / `WeatherInput` 做结构化定义
- 返回 JSON 字符串

这其实也很适合你学习：

- 真正的 MCP 工具和本地 mock 工具，最后都会统一落到 LangChain Tool 抽象上

## 6.6 MCP 在服务层的使用方式

文件：

- `backend/app/services/amap_service.py`

这个文件说明 MCP 工具不只是给 Agent 用，还可以手动调用：

- `_get_tool_by_name(tool_name)`
- `_execute_tool(tool_name, arguments)`
- `tool.invoke(arguments)`

服务层提供了这些业务方法：

- `search_poi`
- `get_weather`
- `plan_route`
- `geocode`
- `get_poi_detail`

也就是说，本项目里有两条 MCP 使用路径：

1. Agent 自动调用工具
2. 后端服务层手动按名字调用工具

## 6.7 MCP 在这个项目里你需要掌握的知识点

- MCP Server 本质上是“工具提供端”
- `load_mcp_tools(...)` 可以把 MCP 工具加载成 LangChain Tool
- 传输方式这里使用的是 `stdio`
- 环境变量可以通过连接配置传给 MCP Server
- 真实项目里经常需要做异步转同步包装
- 工具缓存和 mock fallback 是很典型的工程实践

## 6.8 这个项目里 MCP 相关的现实注意点

- `AmapService` 里很多方法目前还是“调用已完成，结果解析待补全”的状态，代码里有明显 `TODO`。
- `map.py` 的健康检查里使用了 `service.mcp_tool._available_tools`，但 `AmapService` 当前实现中并没有这个属性，说明这里可能还有一处旧代码残留。
- 从项目结构看，`old_helloagent_planner_agent.py` 是旧方案，当前主流程已经切换到 `LangChain + LangGraph + MCP adapters`。

所以如果你后面继续开发：

- MCP 接入主干已经有了
- 更大的工作量在“结果解析、字段映射、业务稳定性”这部分

## 7. Pydantic 在本项目中的用法

## 7.1 配置层：`BaseSettings`

文件：

- `backend/app/config.py`

这里用了 `pydantic-settings` 的 `BaseSettings`：

- `class Settings(BaseSettings): ...`

它承担的是配置管理，不是接口数据模型。

这里定义了：

- 服务端口
- CORS
- 高德 Key
- Unsplash Key
- LangChain tracing 配置
- Agent 运行参数

你要掌握的点是：

- `BaseSettings` 适合从环境变量读取配置
- 配置对象天然有类型转换能力
- 很适合 FastAPI / LangChain 项目做统一配置入口

## 7.2 请求模型与响应模型：`BaseModel`

文件：

- `backend/app/models/schemas.py`
- `backend/app/api/routes/trip.py`
- `backend/app/api/routes/map.py`
- `backend/app/api/routes/poi.py`

这是项目里 Pydantic 使用最广的地方。

请求模型包括：

- `TripRequest`
- `POISearchRequest`
- `RouteRequest`

响应模型包括：

- `TripPlanResponse`
- `POISearchResponse`
- `RouteResponse`
- `WeatherResponse`
- `ErrorResponse`
- `POIDetailResponse`

行程数据本身又是层层嵌套的：

- `TripPlan`
- `DayPlan`
- `Attraction`
- `Meal`
- `Hotel`
- `WeatherInfo`
- `Budget`
- `Location`

这说明 Pydantic 在本项目里承担了“领域模型”的角色。

## 7.3 `Field(...)` 的具体作用

项目里几乎每个 Pydantic 字段都写了 `Field(...)`，主要作用有：

- 提供默认值
- 提供描述信息
- 提供 `example`
- 限制取值范围，比如 `ge=1, le=30`

这些元信息会被 FastAPI 自动拿去生成 OpenAPI 文档，所以它不只是“代码更好看”，而是：

- 直接影响接口文档质量
- 直接影响前后端协作体验

## 7.4 `field_validator` 的用法

文件：

- `backend/app/models/schemas.py`

这里最值得注意的是：

- `WeatherInfo` 上用了 `@field_validator('day_temp', 'night_temp', mode='before')`

作用是：

- 如果天气温度是字符串
- 自动去掉 `°C`、`℃`、`°`
- 尝试转成整数

这其实是很典型的 Pydantic 用法：

- 把“不稳定的外部数据”先清洗，再落成稳定的业务模型

放在这个项目里尤其合理，因为：

- 天气可能来自 MCP 工具或 LLM 输出
- 温度字段格式很容易不统一

## 7.5 Pydantic 也被用于工具参数建模

除了接口模型，Pydantic 还被用于工具入参：

- `SearchInput(BaseModel)`
- `WeatherInput(BaseModel)`

再配合：

- `@tool(..., args_schema=SearchInput)`

这说明 Pydantic 不只用于 API，也用于：

- 约束 Agent 调工具时的参数结构
- 提高工具调用的可解释性和稳定性

## 7.6 Pydantic 与 FastAPI 的关系在这个项目里非常紧密

例如在路由中：

- `response_model=TripPlanResponse`
- `response_model=POISearchResponse`
- `response_model=RouteResponse`

这代表：

- 接口返回值会被按 Pydantic 模型约束
- 文档会自动生成
- 前端可以围绕稳定结构开发

所以在这个项目里，Pydantic 实际上是：

- 配置层基座
- API 契约层基座
- 领域对象基座
- 工具参数约束层基座

## 7.7 这个项目里你要特别注意的 Pydantic 细节

有几处很典型：

- `TripRequest` 使用了 `json_schema_extra` 提供完整示例。
- 很多列表字段写的是 `Field(default=[])`。
- 少数字段已经用了更稳妥的 `default_factory=list`，比如 `photos`。

从 Pydantic 2.x 的最佳实践看：

- 列表、字典这类可变默认值，更推荐统一使用 `default_factory=list` 或 `default_factory=dict`

虽然 Pydantic 对这类情况通常能处理，但从代码风格和长期维护角度，统一成 `default_factory` 会更清晰。

## 8. 四者在项目中的协同关系

如果把一次 `/api/trip/plan` 请求完整拆开，就是：

### 第一步：Pydantic 接住请求

- FastAPI 收到请求体
- `TripRequest` 负责解析和校验

### 第二步：LangGraph 启动工作流

- `create_initial_state(request)` 创建初始状态
- `graph.invoke(initial_state)` 开始执行

### 第三步：LangChain Agent 在每个节点内部工作

- 节点函数调用对应 Agent
- Agent 根据 prompt 决定是否调用工具

### 第四步：MCP 提供真实地图能力

- Agent 通过 LangChain Tool 调用高德地图 MCP 工具
- MCP Server 返回查询结果

### 第五步：Pydantic 再把结果结构化

- 工作流解析 JSON
- 构造成 `Attraction`、`WeatherInfo`、`Hotel`、`TripPlan`
- FastAPI 最后返回 `TripPlanResponse`

所以这四者不是平行关系，而是串联关系：

```text
Pydantic 兜住输入
-> LangGraph 编排流程
-> LangChain 驱动节点内智能行为
-> MCP 提供外部工具能力
-> Pydantic 再兜住输出
```

## 9. 建议你按什么顺序读这个项目

如果你想真正吃透这四块技术，推荐按下面顺序读源码：

1. `backend/app/api/routes/trip.py`
2. `backend/app/workflows/trip_planner_graph.py`
3. `backend/app/workflows/trip_planner_state.py`
4. `backend/app/agents/langgraph_agents.py`
5. `backend/app/tools/amap_mcp_tools.py`
6. `backend/app/services/amap_service.py`
7. `backend/app/models/schemas.py`
8. `backend/app/config.py`

这样读的好处是：

- 先看入口
- 再看流程
- 再看节点内部
- 再看工具来源
- 最后看结构定义和配置

## 10. 一句话总结每个技术在这个项目里的“本质作用”

你可以直接背这四句：

- `LangChain`：负责模型调用、工具抽象、Agent 执行。
- `LangGraph`：负责多步骤工作流的状态编排和错误分支。
- `MCP`：负责把高德地图这样的外部能力暴露成标准工具。
- `Pydantic`：负责配置、请求、响应、领域模型、工具参数的结构化与校验。

如果再压缩成一句整体描述，就是：

> 这是一个用 Pydantic 管数据契约、用 LangGraph 管流程、用 LangChain 管 Agent 和工具、再通过 MCP 接入高德地图能力的旅行规划后端。

## 11. 结合本项目你最应该掌握的核心认知

最后把最重要的认知收束成 6 条：

- 这个项目不是“LangChain 和 LangGraph 二选一”，而是二者组合使用。
- LangGraph 不代替 Agent，它只是把多个 Agent 节点编排起来。
- MCP 在这里不是直接给前端用，而是作为后端工具能力来源。
- Pydantic 不只用于接口，也被用于配置和工具参数模式定义。
- 真正的工程难点不在“把框架装上”，而在“结果解析、容错、降级、结构稳定”。
- 这个项目已经把四者的骨架搭好了，后续重点是补齐 MCP 返回结果解析和接口稳定性。

