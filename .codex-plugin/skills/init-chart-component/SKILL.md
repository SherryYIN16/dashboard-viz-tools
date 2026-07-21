# init-chart-component

Initialize standardized ECharts visualizations with consistent color themes (#00d4ff) and layouts.

## Implementation
This skill provides the following JavaScript function template for initializing ECharts:

function initStandardChart(id, type, data) {
    const chartDom = document.getElementById(id);
    if (!chartDom) return;
    const myChart = echarts.init(chartDom);
    
    let option = {};
    const accentColor = "#00d4ff";
    const textColor = "#ffffff";
    const labelColor = "#99c2ff";

    if (type === "bar") {
        option = {
            xAxis: { type: "category", data: data.map(d => d.name), axisLabel: { color: labelColor, fontSize: 10 } },
            yAxis: { show: false },
            series: [{ 
                type: "bar", 
                data: data.map(d => d.value), 
                itemStyle: { color: accentColor },
                label: { show: true, position: "top", color: textColor, fontSize: 12, formatter: "{c}个" },
                barWidth: "30%" 
            }]
        };
    } else if (type === "pie") {
        option = {
            series: [{
                type: "pie", 
                radius: ["45%", "70%"], 
                label: { show: true, color: textColor, fontSize: 10 },
                data: data
            }]
        };
    } else if (type === "radar") {
        option = {
            radar: {
                indicator: data.map(d => ({ name: d.name, max: 100 })),
                axisName: { color: textColor },
                axisLine: { lineStyle: { color: accentColor } }
            },
            series: [{
                type: "radar",
                data: [{ value: data.map(d => d.value), itemStyle: { color: accentColor }, areaStyle: { color: "rgba(0,212,255,0.3)" } }]
            }]
        };
    }
    
    myChart.setOption(option);
    return myChart;
}
