> [Wiki](Home) ▸ [API](API) ▸ <b>Axis</b>

一个对D3的d3.svg.axis组件的简单封装，在相关[内容发生变化](Context#wiki-on)时自动更新。创建一个axis之前需要先创建[context](Context)。例如

```js
var context = cubism.context(), // a default context
    axis = context.axis(); // a default axis
```

<a name="_axis" href="#wiki-_axis">#</a> <b>axis</b>(<i>selection</i>)

设置一个轴到D3选择器或包含一个或多个SVG节点的容器中，如：

```js
d3.select("body").append("svg")
    .attr("class", "axis")
    .attr("width", 1440)
    .attr("height", 30)
  .append("g")
    .attr("transform", "translate(0,30)")
    .call(axis);
```

想在两边的内边距添加20像素，你可以：

```js
d3.select("body").append("svg")
    .attr("class", "axis")
    .attr("width", 1480)
    .attr("height", 30)
    .style("margin-left", "-20px")
  .append("g")
    .attr("transform", "translate(20,30)")
    .call(axis);
```

如果你想自定义axis轴的表现，你可以在内容变化事件后通过选择和编辑节点的方式处理axis轴的表现。例如，左对齐刻度文字：

```js
d3.select("body").append("svg")
    .attr("class", "axis")
    .attr("width", 1920)
    .attr("height", 1080)
    .call(axis)
    .call(function(svg) {
      context.on("change.axis", function() {
        svg.selectAll("text")
            .attr("x", 10)
            .attr("y", 10)
            .attr("dy", ".71em")
            .attr("text-anchor", "start");
      });
    });
```

<a name="orient" href="#wiki-orient">#</a> axis.<b>orient</b>([<i>orientation</i>])

获取或定义轴的方向位置。如果给了参数，则设置该值，并且返回该值。如果没有明确定义，返回当前的方向位置，默认值为"bottom"底部。其他可用的值为"top"，"bottom"，"left"，"right"。

<a name="ticks" href="#wiki-ticks">#</a> axis.<b>ticks</b>([<i>arguments…</i>])

获取或设置刻度线的方法。你可以设置一个数值来设置几个数值一个刻度线。如果是时间刻度，你还可以设置形如`axis.ticks(d3.time.minutes, 15)`的方式。

你还可以设置刻度线文字的格式化，如：
```js
axis.ticks(20, function(d) { return "$" + d.toFixed(2); });
```

<a name="tickSubdivide" href="#wiki-tickSubdivide">#</a> axis.<b>tickSubdivide</b>([<i>count</i>])

Get or set the tick subdivision count. If <i>count</i> is specified, sets the number of uniform subdivisions to make between major tick marks and returns the axis. If <i>count</i> is not specified, returns the current subdivision count which defaults to zero.

<a name="tickSize" href="#wiki-tickSize">#</a> axis.<b>tickSize</b>([<i>major</i>[‍[, <i>minor</i>], <i>end</i>]‍])

获取或设置刻度线的大小，具体使用请自行实验

```js
axis.tickSize(6); // sets the major, minor and end to 6
axis.tickSize(6, 0); // sets major and minor to 6, end to 0
axis.tickSize(6, 3, 0); // sets major to 6, minor to 3, and end to 0
```

<a name="tickPadding" href="#wiki-tickPadding">#</a> axis.<b>tickPadding</b>([<i>padding</i>])

获取或设置刻度与刻度文字之间的边距，默认3像素。

<a name="tickFormat" href="#wiki-tickFormat">#</a> axis.<b>tickFormat</b>([<i>format</i>])

获取或设置刻度文字。通常用于时间轴上时间的格式化。

<a name="remove" href="#wiki-remove">#</a> axis.<b>remove</b>(<i>selection</i>)

从D3选择器中一处轴，并将所有关联的监听器移除。
Removes the axis from a [D3 selection](/mbostock/d3/wiki/Selections), and removes any associated listeners. This method only removes the contents added by the axis itself; typically, you also want to call [remove](/mbostock/d3/wiki/Selections#wiki-remove) on the selection. For example:

```js
d3.select(".axis")
    .call(axis.remove)
    .remove();
```

Requires that the elements in the selection were previously bound to this axis.