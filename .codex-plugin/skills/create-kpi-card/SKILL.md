# create-kpi-card

Generate a standard dashboard KPI card with the consistent "White Number + Blue Label" style.

## Usage
Provide the title, total count, and a list of metrics (each with a value and label).

## Implementation
This skill provides the following HTML structure to be injected into the dashboard:

<div class="card">
    <div class="title">{{title}} ({{total}}个)</div>
    <div class="metrics-grid">
        {{#each metrics}}
        <div class="kpi-box">
            <div class="kpi-num">{{value}}个</div>
            <div class="kpi-label">{{label}}</div>
        </div>
        {{/each}}
    </div>
    <div id="chart-{{id}}" class="chart-area"></div>
</div>
