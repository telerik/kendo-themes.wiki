This article contains information and guidelines for the components Rendering in the kendo-themes repository.

## In This Article

* [Overview](#overview)
* [Component Blocks](#component-blocks)
    * [Specs](#specs)
    * [Templates](#templates)
    * [Tests](#tests)
* [Contribution Guidelines](#contribution-guidelines)

## Overview
The component rendering guidelines in the kendo-themes repository ensures consistency, maintainability, and clarity in how Kendo components are rendered and tested. These guidelines cover specs, templates, and tests, which collectively define and validate the rendering process.

## Component Blocks
The rendering of each Kendo Component is defined in the `/packages/html/{component}` folders through specs, templates, and tests. The layout of each component folder is as follows:
```
├── templates/
│   └── template.tsx (templates)
├── tests/
│   └── test.tsx (tests)
├── component.spec.tsx (specs)
├── index.ts
```

### Specs
Specifications (specs) are the fundamental elements that define a component's rendering. They outline the options, states, and properties of the component's elements, including their classes, default options, and HTML structure under various conditions, as well as their behavior. Specs serve as the building blocks for the overall structure of the component. **Example:** [button spec](https://github.com/telerik/kendo-themes/blob/develop/packages/html/src/button/button.spec.tsx)
### Templates
Templates are the key blocks of the rendering test process and are located in the `templates/` folder of each component. They utilize the specs to provide practical examples of the components. The purpose of templates is to define various component examples that serve as reference points for rendering tests. The testing suites use these templates, and the results of their rendering are compared to the actual rendering of the components. **Example:** [icon button template](https://github.com/telerik/kendo-themes/blob/develop/packages/html/src/button/templates/icon-button.tsx),
[text button template](https://github.com/telerik/kendo-themes/blob/develop/packages/html/src/button/templates/text-button.tsx)
### Tests
The main purpose of the tests is to utilize the specs and templates in different scenarios, where all options, states, fillModes, sizes, props, and other configurable properties test cases are covered. The test's rendering is used for the [Visual Tests](https://github.com/telerik/kendo-themes/wiki/Visual-Tests) of the kendo-themes repo. **Example:** [button test](https://github.com/telerik/kendo-themes/blob/develop/packages/html/src/button/tests/button.tsx)

## Contribution Guidelines

When creating or maintaining templates in the kendo-themes repository, follow these guidelines to ensure consistency and simplicity:

1. **Realistic Initialization:**
Templates should reflect scenarios that are achievable using the actual suites' component initialization. Avoid introducing states or configurations that cannot be replicated in the suite's component.

2. **Keep It Simple and Specific:**
Templates should be straightforward, focused on a single purpose, and designed to test one specific example or scenario. Avoid overcomplicating templates with multiple test cases.

3. **Consistency in Data and Configuration:**
If templates involve data or configuration items, ensure that these elements remain consistent across all templates. This enhances simplicity and improves readability.

By adhering to these guidelines, templates will remain clear, maintainable, and effective for testing.