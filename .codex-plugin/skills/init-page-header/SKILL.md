# init-page-header

Generates a standardized, theme-compliant header for dashboard screens.

## Implementation
This skill provides the following HTML template:

<div class='header'>{{title}}</div>

## CSS Dependencies
Include the following in your styles:
.header {
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 22px;
    font-weight: bold;
    color: #fff;
    border-bottom: 1px solid #265599;
    background: rgba(10, 25, 55, 0.5);
    letter-spacing: 2px;
}

## Best Practices
- **Encoding**: Always ensure the HTML file uses <meta charset='UTF-8'>.
- **Placement**: Place the header immediately before the main viewport container.
