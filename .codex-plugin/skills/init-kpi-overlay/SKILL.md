# init-kpi-overlay

Generates a centered, semi-transparent KPI display overlay for dashboard cards.

## Implementation
This skill provides the following HTML and CSS structure:

<div class='kpi-container'>
    <div class='kpi-box'>
        <div class='kpi-num'>{{value}}</div>
        <div class='kpi-label'>{{label}}</div>
    </div>
</div>

## CSS
.kpi-container { 
    display: flex; 
    justify-content: center; 
    margin-bottom: 15px; 
}
.kpi-box { 
    text-align: center; 
    padding: 10px 20px; 
    background: rgba(0, 212, 255, 0.15); 
    border: 1px solid rgba(0, 212, 255, 0.3); 
    border-radius: 6px; 
    backdrop-filter: blur(4px); 
}
.kpi-num { font-size: 20px; font-weight: bold; color: #ffffff; }
.kpi-label { font-size: 10px; color: #99c2ff; margin-top: 4px; }
