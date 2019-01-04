With the new switch variables introduced in the latest release, the default styling of the switch component for each of the SASS themes can be modified to match the desired layout.

The following article will demonstrate how the variables should be tweeked in order to achieve any of the predefined additional layouts of the switch component.

*  [Default Theme](#default-theme)
*  [Material Theme](#material-theme)
*  [Bootstrap Theme](#bootstrap-theme)

# Default Theme

### Layout

![default-default](https://user-images.githubusercontent.com/45764088/50648170-2527ab80-0f83-11e9-8ef0-8f9d8bf0fb1d.png)

## Version 1

### Layout

![default-v1](https://user-images.githubusercontent.com/45764088/50648214-44bed400-0f83-11e9-8a42-bd479485a606.png)

### Code
````
$switch-container-border-width: 1px !default;
$switch-container-padding-x: 2px !default;

$switch-handle-size: 2.4em !default;

$switch-container-shadow: null !default;
$switch-container-hovered-shadow: null !default;
$switch-container-focused-shadow: inset 0 0 0 2px rgba(0, 0, 0, .06) !default;

$switch-on-bg: white !default;
$switch-on-text: $base-text !default;
$switch-on-border: $base-border !default;

$switch-on-hovered-bg: $switch-on-bg !default;
$switch-on-hovered-border: rgba(0, 0, 0, 0.15) !default;

$switch-on-handle-bg: $accent !default;
$switch-on-handle-border: $switch-on-handle-bg !default;

$switch-on-handle-hovered-bg: shade( $accent ) !default;
$switch-on-handle-hovered-border: $switch-on-handle-hovered-bg !default;

$switch-off-border: $base-border !default;

$switch-off-hovered-border: rgba(0, 0, 0, 0.15) !default;

$switch-off-handle-bg: darken( white, 5 ) !default;
$switch-off-handle-border: $base-border !default;

$switch-off-handle-hovered-bg: darken( white, 7 ) !default;
$switch-off-handle-hovered-border: rgba(0, 0, 0, 0.15) !default;
````

## Version 2

### Layout

![default-v2](https://user-images.githubusercontent.com/45764088/50648225-530cf000-0f83-11e9-8b78-b171af7e99d0.png)


### Code
````
$switch-border-radius: 2px !default;

$switch-container-border-width: 1px !default;
$switch-container-padding-x: 2px !default;

$switch-handle-size: 2.4em !default;
$switch-handle-border-radius: 1px !default;

$switch-container-shadow: null !default;
$switch-container-hovered-shadow: null !default;
$switch-container-focused-shadow: inset 0 0 0 2px rgba(0, 0, 0, .06) !default;

$switch-on-bg: white !default;
$switch-on-text: $base-text !default;
$switch-on-border: $base-border !default;

$switch-on-hovered-bg: $switch-on-bg !default;
$switch-on-hovered-border: rgba(0, 0, 0, 0.15) !default;

$switch-on-handle-bg: darken( $accent, 5 ) !default;
$switch-on-handle-border: $switch-on-handle-bg !default;

$switch-on-handle-hovered-bg: shade( $accent ) !default;
$switch-on-handle-hovered-border: $switch-on-handle-hovered-bg !default;

$switch-off-border: $base-border !default;

$switch-off-handle-bg: darken( white, 5 ) !default;
$switch-off-handle-border: $base-border !default;

$switch-off-handle-hovered-bg: darken( white, 7 ) !default;
$switch-off-handle-hovered-border: rgba(0, 0, 0, 0.15) !default;
````

## Version 3

### Layout

![default-v3](https://user-images.githubusercontent.com/45764088/50648274-72a41880-0f83-11e9-8282-72d1c7b6af6c.png)


### Code

````
$switch-track-size: 1.8em !default;

$switch-handle-size: 3em !default;
$switch-handle-border-width: 0 !default;

$switch-container-hovered-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15) !default;
$switch-container-focused-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15), inset 0 0 0 3px rgba(0, 0, 0, .06) !default;

$switch-on-handle-border: null !default;
$switch-on-handle-shadow: inset 0 0 0 1px $base-border !default;

$switch-on-handle-hovered-border: null !default;

$switch-off-focused-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15) !default;

$switch-off-handle-shadow: inset 0 0 0 1px $base-border !default;
````

## Version 4

### Layout

![default-v4](https://user-images.githubusercontent.com/45764088/50648291-7afc5380-0f83-11e9-8d1e-4b5b9858fd81.png)


### Code
````
$switch-label-display: none !default;

$switch-on-hovered-bg: shade( $accent ) !default;

$switch-on-handle-bg: white !default;

$switch-on-handle-hovered-bg: $switch-on-handle-bg !default;

$switch-off-bg: darken( white, 5 ) !default;

$switch-off-hovered-bg: darken( white, 7 ) !default;
````

# Material Theme

### Layout

![material-default](https://user-images.githubusercontent.com/45764088/50648920-26f26e80-0f85-11e9-8cbd-9c8b204bfe99.png)

## Version 1

### Layout
![material-v1](https://user-images.githubusercontent.com/45764088/50648924-28239b80-0f85-11e9-914a-f31d5dfed781.png)

### Code
````
$switch-size: 6em !default;

$switch-track-size: 3em !default;
$switch-container-padding-x: 3px !default;

$switch-label-display: inline !default;
$switch-label-outer-spacing: 8px !default;
$switch-label-text-transform: capitalize !default;

$switch-container-shadow: inset 0 0 0 1px rgba(black, .42) !default;
$switch-container-hovered-shadow: inset 0 0 0 1px rgba(black, .87) !default;
$switch-container-focused-shadow: inset 0 0 0 1px $accent !default;

$switch-on-bg: white !default;
$switch-on-text: $text-color !default;

$switch-on-focused-bg: $switch-on-bg !default;

$switch-on-hovered-bg: white !default;

$switch-off-bg: white !default;
$switch-off-text: $text-color !default;

$switch-off-focused-bg: $switch-off-bg !default;

$switch-off-hovered-bg: white !default;

$switch-off-handle-bg: rgba(black, .38) !default;

$switch-off-handle-hovered-bg:  rgba(black, .5) !default;
````

## Version 2

### Layout
![material-v2](https://user-images.githubusercontent.com/45764088/50648927-2954c880-0f85-11e9-8765-9fd5484a6ccf.png)

### Code
````
$switch-size: 6em !default;

$switch-track-size: 3em !default;
$switch-container-padding-x: 2px !default;

$switch-on-bg: $accent !default;

$switch-on-hovered-bg: lighten( $accent, 8) !default;

$switch-on-hovered-bg: lighten( $accent, 8) !default;

$switch-on-handle-bg: white !default;
$switch-on-handle-shadow: null !default;

$switch-off-handle-bg: white !default;
````

## Version 3

### Layout
![material-v3](https://user-images.githubusercontent.com/45764088/50648929-2bb72280-0f85-11e9-8a3e-0d17aea916b1.png)


### Code
````
$switch-size: 6em !default;

$switch-track-size: 3em !default;
$switch-container-padding-x: 2px !default;

$switch-label-display: inline !default;
$switch-label-outer-spacing: 8px !default;
$switch-label-text-transform: capitalize !default;

$switch-on-bg: $accent !default;

$switch-on-focused-bg: lighten( $accent, 8) !default;

$switch-on-hovered-bg: lighten( $accent, 8) !default;

$switch-on-handle-bg: white !default;
$switch-on-handle-shadow: null !default;

$switch-off-handle-bg: white !default;
````

# Bootstrap Theme
### Layout
![bootstrap-default](https://user-images.githubusercontent.com/45764088/50649409-7ab18780-0f86-11e9-8f59-24ead054b7aa.png)

## Version 1

### Layout
![bootstrap-v1](https://user-images.githubusercontent.com/45764088/50649411-7be2b480-0f86-11e9-97fa-01924a1c6391.png)


### Code

````
$switch-label-display: inline !default;
$switch-label-text-transform: capitalize !default;

$switch-container-shadow: inset 0 0 0 1px darken($button-bg, 7) !default;
$switch-container-focused-shadow: none !default;

$switch-on-bg: white !default;
$switch-on-text: $text-color !default;
$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-on-hovered-bg: white !default;

$switch-on-handle-bg: $accent !default;

$switch-on-handle-hovered-bg: darken($accent, 8) !default;

$switch-off-bg: white !default;
$switch-off-text: $text-color !default;
$switch-off-border: darken($button-bg, 7) !default;
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-off-hovered-bg: white !default;

$switch-off-handle-bg: $button-bg !default;

$switch-off-handle-hovered-bg: darken($button-bg, 8) !default;
````

## Version 2

### Layout
![bootstrap-v2](https://user-images.githubusercontent.com/45764088/50649415-7d13e180-0f86-11e9-8f37-888ce181ca2e.png)


### Code

````
$switch-size: 6em !default;

$switch-container-padding-x: 1px !default;

$switch-handle-size: 3em !default;

$switch-label-display: inline !default;
$switch-label-text-transform: capitalize !default;

$switch-container-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1) !default;
$switch-container-focused-shadow: none !default;

$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-on-hovered-bg: darken($accent, 8) !default;
$switch-on-hovered-text: white !default;

$switch-on-handle-bg: $button-bg !default;

$switch-on-handle-hovered-bg: darken($button-bg, 8) !default;

$switch-off-bg: white !default;
$switch-off-text: $text-color !default;
$switch-off-border: darken($button-bg, 7) !default;
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-off-hovered-bg: white !default;

$switch-off-handle-bg: $button-bg !default;

$switch-off-handle-hovered-bg: darken($button-bg, 8) !default;
````

## Version 3

### Layout
![bootstrap-v3](https://user-images.githubusercontent.com/45764088/50649419-7e450e80-0f86-11e9-8675-55843ecefb8a.png)


### Code
````
$switch-track-size: 2em !default;
$switch-container-padding-x: 0 !default;

$switch-handle-size: 2.5em !default;

$switch-label-display: inline !default;
$switch-label-text-transform: capitalize !default;

$switch-container-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1) !default;
$switch-container-focused-shadow: inset 0 0 0 3px lighten($accent, 25) !default;

$switch-on-focused-shadow: null !default;

$switch-on-hovered-bg: darken($accent, 8) !default;
$switch-on-hovered-text: white !default;

$switch-on-handle-bg: $button-bg !default;
$switch-on-handle-border: $button-bg !default;

$switch-on-handle-hovered-bg: darken($button-bg, 8) !default;
$switch-on-handle-hovered-border: darken($button-bg, 8) !default;

$switch-off-bg: white !default;
$switch-off-text: $text-color !default;
$switch-off-border: darken($button-bg, 7) !default;

$switch-off-hovered-bg: white !default;

$switch-off-handle-bg: $button-bg !default;
$switch-off-handle-border: $button-bg !default;

$switch-off-handle-hovered-bg: darken($button-bg, 8) !default;
$switch-off-handle-hovered-border: darken($button-bg, 8) !default;
````

## Version 4

### Layout
![bootstrap-v4](https://user-images.githubusercontent.com/45764088/50649421-7f763b80-0f86-11e9-90d9-b72d4b4563b3.png)


### Code
````
$switch-border-radius: 0 !default;

$switch-handle-border-radius: 0 !default;
$switch-handle-border-width: 1px !default;

$switch-label-display: inline !default;
$switch-label-text-transform: capitalize !default;

$switch-container-shadow: inset 0 0 0 1px darken($button-bg, 7) !default;
$switch-container-focused-shadow: none !default;

$switch-on-bg: white !default;
$switch-on-text: $text-color !default;
$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-on-hovered-bg: white !default;

$switch-on-handle-bg: $accent !default;
$switch-on-handle-border: $switch-on-handle-bg !default;

$switch-on-handle-hovered-bg: darken($accent, 8) !default;
$switch-on-handle-hovered-border: darken($switch-on-handle-hovered-bg, 2) !default;

$switch-off-bg: white !default;
$switch-off-text: $text-color !default;
$switch-off-border: darken($button-bg, 7) !default;
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5) !default;

$switch-off-hovered-bg: white !default;

$switch-off-handle-bg: $button-bg !default;
$switch-off-handle-border: $switch-off-handle-bg !default;

$switch-off-handle-hovered-bg: darken($button-bg, 8) !default;
$switch-off-handle-hovered-border: darken($switch-off-handle-hovered-bg, 2) !default;
````
## Version 5

### Layout
![bootstrap-v5](https://user-images.githubusercontent.com/45764088/50649428-813fff00-0f86-11e9-9801-5136b2213adf.png)


### Code
````
$switch-label-display: inline !default;
$switch-label-text-transform: capitalize !default;
````
