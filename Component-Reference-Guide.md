This page serves as a reference for the reusable components in the codebase. Each component is documented with its purpose, available props, and usage examples. This guide will act as a tool for understanding the components in the codebase.

## Table of Contents
- [ClampedText](#clampedtext)

## ClampedText

The `ClampedText` component is a utility that extends Tailwind's CSS `line-clamp-#` styling for handling text truncation. It ensures text is truncated to a specified number of lines and displays an ellipsis (`...`) when the limit is exceeded. When the text is truncated a browser tooltip shows the full content on hover.

### Purpose
- **Reusable Logic**: Encapsulates the logic for detecting and handling truncated text, saving time and avoiding repetition.

### Clamped Text Properties

| **Property Name** | **Type**            | **Default Value** | **Description**                                                                 |
|---------------|---------------------|-------------|---------------------------------------------------------------------------------|
| `as`          | `React.ElementType` | `"div"`     | The HTML element or custom component used to wrap the clamped text. |
| `children`    | `React.ReactNode`   | `N/A`       | The text to be clamped.                                             |
| `lines`       | `number`            | `2`         | The maximum number of lines to display before truncating.                      |
| `className`   | `string`            | `""`        | Additional CSS or Tailwind classes for styling the wrapper element.            |


### Example Usage

#### Truncating a Long Title
This example demonstrates how to use `ClampedText` to truncate a long title to 3 lines, using the `h3` HTML element.

```
<ClampedText as="h3" lines={3} className="card-title text-sm">
    The Unexpected Journey of Implementing Tailwind CSS Utilities Like Line Clamping in Web Development to Create Dynamic, Responsive, and Elegant User Interfaces
</ClampedText>
```