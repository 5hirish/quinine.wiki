# Responsive UI Guide for Tonic IDE Core

This guide will help you understand how to create responsive UIs for Tonic IDE Core, ensuring a great user experience across different screen sizes and devices.

## Best Practices for Responsive UI

1. **Use relative units**: Instead of using absolute units (like pixels) for positioning and sizing your UI elements, use relative units such as percentages, aspect ratios, or MediaQuery to make your layout adapt to different screen sizes.
1. **Utilize LayoutBuilder**: The LayoutBuilder widget provides the parent widget's constraints, allowing you to create responsive layouts based on the available space. This can be helpful for adjusting the layout based on screen size or orientation.
1. **Create reusable widgets**: Create widgets that can adapt their appearance based on the available space. This will allow you to reuse these widgets in different parts of your application and make your UI more maintainable.
1. **Use device-specific features**: Take advantage of platform-specific features, such as SafeArea and MediaQuery, to ensure your UI looks great on all devices.

## Responsive Framework Package

One package that can help make building responsive UIs in Flutter easier is the `responsive_framework` package. This package provides a set of tools to make it easy to create responsive layouts and adapt your UI to different screen sizes.

By following these guidelines, you can create responsive UIs for Tonic IDE Core that adapt well to different screen sizes and devices.

With the `responsive_framework` package, you can define breakpoints for different screen sizes and choose how your UI should adapt to these breakpoints. The package also includes a set of useful widgets, such as `ResponsiveRow`, `ResponsiveColumn`, and `ResponsiveGridView`, which can help you create responsive layouts more easily.

For more information on the responsive_framework package and how to use it, check out the [official documentation](https://pub.dev/packages/responsive_framework).