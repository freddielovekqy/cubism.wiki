> [Wiki](Home) ▸ <b>API</b>

Cubism中的所有变量都是在名为`cubism`的命名空间下的作用域内。从 [cubism.context](Cubism#wiki-context)开始

## [cubism](Cubism)

* [cubism.context](Cubism#wiki-context) - 创建一个新的内容.
* [cubism.option](Cubism#wiki-option) - 从URL查询语句中解析出一个可选参数
* [cubism.options](Cubism#wiki-options) - 从URL查询语句中解析出一堆可选参数
* [cubism.version](Cubism#wiki-version) - determine the current semantic version number.

## [context](Context)

* [context.step](Context#wiki-step) - 获取或设置多久（ms）刷新获取一次数据
* [context.size](Context#wiki-size) - 获取或设置一页显示多少个数值
* [context.serverDelay](Context#wiki-serverDelay) - 获取或设置服务器端延迟时间（ms）
* [context.clientDelay](Context#wiki-clientDelay) - 获取或设置客户端延迟时间（ms）
* [context.on](Context#wiki-on) - 添加，获取或去除一个事件监听
* [context.graphite](Context#wiki-graphite) - create a source for Graphite metrics.
* [context.cube](Context#wiki-cube) - create a source for Cube metrics.
* [context.librato](Context#wiki-librato) - create a source for Librato metrics.
* [context.constant](Context#wiki-constant) - create a constant-value metric.
* [context.horizon](Context#wiki-horizon) - 创建一个地平线图表.
* [context.comparison](Context#wiki-comparison) - create a comparison chart.
* [context.axis](Context#wiki-axis) - 创建一个坐标轴
* [context.rule](Context#wiki-rule) - 创建一个标尺
* [context.focus](Context#wiki-focus) - focus the specified index (for mousemove interaction).
* [context.scale](Context#wiki-scale) - get the <i>x</i>-scale.
* [context.stop](Context#wiki-stop) - 停止内容，暂停所有事件
* [context.start](Context#wiki-start) - 重启内容
* [context.metric](Context#wiki-metric) - 定义一个新的指标实现（一个生成数据的方法）

## [ganglia](Ganglia)

* [gangliaWeb.metric](Ganglia#wiki-metric) - create a Ganglia metric.
* [gangliaWeb.toString](Ganglia#wiki-metric) - returns title of the metric.

## [graphite](Graphite)

* [graphite.metric](Graphite#wiki-metric) - create a Graphite metric.
* [graphite.find](Graphite#wiki-find) - query the Graphite server to find metrics.
* [graphite.toString](Graphite#wiki-toString) - get the Graphite host URL.

## [cube](Cube)

* [cube.metric](Cube#wiki-metric) - create a Cube metric.
* [cube.toString](Cube#wiki-toString) - get the Cube host URL.

## [librato](Librato)

* [librato.metric](Librato#wiki-metric) - create a Librato metric.

## [metric](Metric)

* [metric.valueAt](Metric#wiki-valueAt) - get the value of the metric at the given index.
* [metric.extent](Metric#wiki-extent) - get the minimum and maximum metric value.
* [metric.add](Metric#wiki-add) - add another metric or constant to this metric.
* [metric.subtract](Metric#wiki-subtract) - subtract another metric or constant from this metric.
* [metric.multiply](Metric#wiki-multiply) - multiply this metric by another metric or constant.
* [metric.divide](Metric#wiki-divide) - divide this metric by another metric or constant.
* [metric.shift](Metric#wiki-shift) - time-shift this metric.
* [metric.on](Metric#wiki-on) - add, get or remove a listener for "change" events.
* [metric.context](Metric#wiki-context) - get the metric's parent context.
* [metric.toString](Metric#wiki-toString) - get the metric's associated expression, if any.

## [horizon](Horizon)

* [horizon](Horizon#wiki-_horizon) - apply the horizon chart to a D3 selection.
* [horizon.mode](Horizon#wiki-mode) - get or set the horizon mode ("offset" or "mirror").
* [horizon.height](Horizon#wiki-height) - get or set the chart height in pixels.
* [horizon.metric](Horizon#wiki-metric) - get or set the chart metric.
* [horizon.scale](Horizon#wiki-scale) - get or set the y-scale.
* [horizon.extent](Horizon#wiki-extent) - get or set the chart extent (if not automatic).
* [horizon.title](Horizon#wiki-title) - get or set the chart title.
* [horizon.format](Horizon#wiki-format) - get or set the chart's value format function.
* [horizon.colors](Horizon#wiki-colors) - get or set the horizon layer colors.
* [horizon.remove](Horizon#wiki-remove) - remove the horizon chart from a D3 selection.

## [comparison](Comparison)

* [comparison](Comparison#wiki-_comparison) - apply the comparison chart to a D3 selection.
* [comparison.height](Comparison#wiki-height) - get or set the chart height in pixels.
* [comparison.primary](Comparison#wiki-primary) - get or set the primary metric.
* [comparison.secondary](Comparison#wiki-secondary) - get or set the comparison metric.
* [comparison.scale](Comparison#wiki-scale) - get or set the y-scale.
* [comparison.extent](Comparison#wiki-extent) - get or set the chart extent (if not automatic).
* [comparison.title](Comparison#wiki-title) - get or set the chart title.
* [comparison.formatPrimary](Comparison#wiki-formatPrimary) - get or set the primary value format function.
* [comparison.formatChange](Comparison#wiki-formatChange) - get or set the percentage change format function.
* [comparison.colors](Comparison#wiki-colors) - get or set the comparison colors (positive and negative).
* [comparison.stroke](Comparison#wiki-stroke) - get or set the primary metric's stroke color.
* [comparison.strokeWidth](Comparison#wiki-strokeWidth) - get or set the primary metric's stroke width.
* [comparison.fill](Comparison#wiki-fill) - get or set the primary metric's fill color.
* [comparison.remove](Comparison#wiki-remove) - remove the chart from a D3 selection.

## [axis](Axis)

* [axis](Axis#wiki-_axis) - apply an axis generator to a D3 selection.
* [axis.orient](Axis#wiki-orient) - get or set the axis orientation.
* [axis.ticks](Axis#wiki-ticks) - control how ticks are generated for the axis.
* [axis.tickSubdivide](Axis#wiki-tickSubdivide) - optionally subdivide ticks uniformly.
* [axis.tickSize](Axis#wiki-tickSize) - specify the size of major, minor and end ticks.
* [axis.tickPadding](Axis#wiki-tickPadding) - specify padding between ticks and tick labels.
* [axis.tickFormat](Axis#wiki-tickFormat) - override the tick formatting for labels.
* [axis.remove](Axis#wiki-remove) - remove the axis from a D3 selection.

## [rule](Rule)

* [rule](Rule#wiki-_rule) - apply a rule generator to a D3 selection.
* [rule.metric](Rule#wiki-metric) - generate rules at each non-zero value for the given metric.
* [rule.remove](Rule#wiki-remove) - remove the rule from a D3 selection.