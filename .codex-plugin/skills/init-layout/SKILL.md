# init-layout

Generates standardized Grid layout structures for dashboard screens.

## Implementation
This skill provides CSS classes for different layout hierarchies. Add these to your stylesheet and apply the class to your '.main' container.

### CSS
.main { 
    display: grid; 
    gap: 15px; 
}
.layout-side-center-side { grid-template-columns: 1fr 2fr 1fr; }
.layout-full { grid-template-columns: 1fr; }
.layout-grid-4 { grid-template-columns: repeat(2, 1fr); }
.layout-top-bottom { grid-template-rows: 1fr 2fr; }
.layout-sidebar-main { grid-template-columns: 250px 1fr; }

## Usage
- **layout-side-center-side**: Classic focus layout (Side-Center-Side).
- **layout-full**: Single column grid for long-form data.
- **layout-grid-4**: Four-grid equal-weight layout (2x2).
- **layout-top-bottom**: Hierarchical layout (Header-focused).
- **layout-sidebar-main**: Sidebar navigation with main content area.
