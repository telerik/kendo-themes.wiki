With the new Switch variables that were introduced in the latest release, the default styling of the Switch component for each of the SASS themes can be modified to match the desired layout.

This article demonstrates how to tweak the variables and achieve any of the additional predefined layouts of the Switch component.

* [Default Theme](#default-theme)
    * [Default Layout](#default-layout)
    * [Default Version 1](#default-version-1)
      * [DefaultV1 Layout](#defaultv1-layout)
      * [DefaultV1 Code](#defaultv1-code) 
    * [Default Version 2](#default-version-2)
      * [DefaultV2 Layout](#defaultv2-layout)
      * [DefaultV2 Code](#defaultv2-code) 
    * [Default Version 3](#default-version-3)
      * [DefaultV3 Layout](#defaultv3-layout)
      * [DefaultV3 Code](#defaultv3-code) 
    * [Default Version 4](#default-version-4)
      * [DefaultV4 Layout](#defaultv4-layout)
      * [DefaultV4 Code](#defaultv4-code) 
* [Material Theme](#material-theme)
    * [Material Layout](#material-layout)
    * [Material Version 1](#material-version-1)
      * [MaterialV1 Layout](#materialv1-layout)
      * [MaterialV1 Code](#materialv1-code) 
    * [Material Version 2](#material-version-2)
      * [MaterialV2 Layout](#materialv2-layout)
      * [MaterialV2 Code](#materialv2-code) 
    * [Material Version 3](#material-version-3)
      * [MaterialV3 Layout](#materialv3-layout)
      * [MaterialV3 Code](#materialv3-code) 
* [Bootstrap Theme](#bootstrap-theme)
    * [Bootstrap Layout](#bootstrap-layout)
    * [Bootstrap Version 1](#bootstrap-version-1)
      * [BootstrapV1 Layout](#bootstrapv1-layout)
      * [BootstrapV1 Code](#bootstrapv1-code) 
    * [Bootstrap Version 2](#bootstrap-version-2)
      * [BootstrapV2 Layout](#bootstrapv2-layout)
      * [BootstrapV2 Code](#bootstrapv2-code) 
    * [Bootstrap Version 3](#bootstrap-version-3)
      * [BootstrapV3 Layout](#bootstrapv3-layout)
      * [BootstrapV3 Code](#bootstrapv3-code) 
    * [Bootstrap Version 4](#bootstrap-version-4)
      * [BootstrapV4 Layout](#bootstrapv4-layout)
      * [BootstrapV4 Code](#bootstrapv4-code) 
    * [Bootstrap Version 5](#bootstrap-version-5)
      * [BootstrapV5 Layout](#bootstrapv5-layout)
      * [BootstrapV5 Code](#bootstrapv5-code) 

## Default Theme

### Default Layout

![default-default](https://user-images.githubusercontent.com/45764088/50648170-2527ab80-0f83-11e9-8ef0-8f9d8bf0fb1d.png)

### Default Version 1

#### DefaultV1 Layout

![default-v1](https://user-images.githubusercontent.com/45764088/50648214-44bed400-0f83-11e9-8a42-bd479485a606.png)

#### DefaultV1 Code

````scss
$switch-container-border-width: 1px;
$switch-container-padding-x: 2px;

$switch-handle-size: 2.4em;

$switch-container-shadow: null;
$switch-container-hovered-shadow: null;
$switch-container-focused-shadow: inset 0 0 0 2px rgba(0, 0, 0, .06);

$switch-on-bg: white;
$switch-on-text: $base-text;
$switch-on-border: $base-border;

$switch-on-hovered-bg: $switch-on-bg;
$switch-on-hovered-border: rgba(0, 0, 0, 0.15);

$switch-on-handle-bg: $accent;
$switch-on-handle-border: $switch-on-handle-bg;

$switch-on-handle-hovered-bg: shade( $accent );
$switch-on-handle-hovered-border: $switch-on-handle-hovered-bg;

$switch-off-border: $base-border;

$switch-off-hovered-border: rgba(0, 0, 0, 0.15);

$switch-off-handle-bg: darken( white, 5 );
$switch-off-handle-border: $base-border;

$switch-off-handle-hovered-bg: darken( white, 7 );
$switch-off-handle-hovered-border: rgba(0, 0, 0, 0.15);
````

### Default Version 2

#### DefaultV2 Layout

![default-v2](https://user-images.githubusercontent.com/45764088/50648225-530cf000-0f83-11e9-8b78-b171af7e99d0.png)

#### DefaultV2 Code

````scss
$switch-border-radius: 2px;

$switch-container-border-width: 1px;
$switch-container-padding-x: 2px;

$switch-handle-size: 2.4em;
$switch-handle-border-radius: 1px;

$switch-container-shadow: null;
$switch-container-hovered-shadow: null;
$switch-container-focused-shadow: inset 0 0 0 2px rgba(0, 0, 0, .06);

$switch-on-bg: white;
$switch-on-text: $base-text;
$switch-on-border: $base-border;

$switch-on-hovered-bg: $switch-on-bg;
$switch-on-hovered-border: rgba(0, 0, 0, 0.15);

$switch-on-handle-bg: darken( $accent, 5 );
$switch-on-handle-border: $switch-on-handle-bg;

$switch-on-handle-hovered-bg: shade( $accent );
$switch-on-handle-hovered-border: $switch-on-handle-hovered-bg;

$switch-off-border: $base-border;

$switch-off-handle-bg: darken( white, 5 );
$switch-off-handle-border: $base-border;

$switch-off-handle-hovered-bg: darken( white, 7 );
$switch-off-handle-hovered-border: rgba(0, 0, 0, 0.15);
````

### Default Version 3

#### DefaultV3 Layout

![default-v3](https://user-images.githubusercontent.com/45764088/50648274-72a41880-0f83-11e9-8282-72d1c7b6af6c.png)

#### DefaultV3 Code

````scss
$switch-track-size: 1.8em;

$switch-handle-size: 3em;
$switch-handle-border-width: 0;

$switch-container-hovered-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15);
$switch-container-focused-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15), inset 0 0 0 3px rgba(0, 0, 0, .06);

$switch-on-handle-border: null;
$switch-on-handle-shadow: inset 0 0 0 1px $base-border;

$switch-on-handle-hovered-border: null;

$switch-off-focused-shadow: inset 0 0 0 1px rgba(0, 0, 0, .15);

$switch-off-handle-shadow: inset 0 0 0 1px $base-border;
````

### Default Version 4

#### DefaultV4 Layout

![default-v4](https://user-images.githubusercontent.com/45764088/50648291-7afc5380-0f83-11e9-8d1e-4b5b9858fd81.png)

#### DefaultV4 Code

````scss
$switch-label-display: none;

$switch-on-hovered-bg: shade( $accent );

$switch-on-handle-bg: white;

$switch-on-handle-hovered-bg: $switch-on-handle-bg;

$switch-off-bg: darken( white, 5 );

$switch-off-hovered-bg: darken( white, 7 );
````

## Material Theme

### Material Layout

![material-default](https://user-images.githubusercontent.com/45764088/50648920-26f26e80-0f85-11e9-8cbd-9c8b204bfe99.png)

### Material Version 1

#### MaterialV1 Layout
![material-v1](https://user-images.githubusercontent.com/45764088/50648924-28239b80-0f85-11e9-914a-f31d5dfed781.png)

#### MaterialV1 Code

````scss
$switch-size: 6em;

$switch-track-size: 3em;
$switch-container-padding-x: 3px;

$switch-label-display: inline;
$switch-label-outer-spacing: 8px;
$switch-label-text-transform: capitalize;

$switch-container-shadow: inset 0 0 0 1px rgba(black, .42);
$switch-container-hovered-shadow: inset 0 0 0 1px rgba(black, .87);
$switch-container-focused-shadow: inset 0 0 0 1px $accent;

$switch-on-bg: white;
$switch-on-text: $text-color;

$switch-on-focused-bg: $switch-on-bg;

$switch-on-hovered-bg: white;

$switch-off-bg: white;
$switch-off-text: $text-color;

$switch-off-focused-bg: $switch-off-bg;

$switch-off-hovered-bg: white;

$switch-off-handle-bg: rgba(black, .38);

$switch-off-handle-hovered-bg:  rgba(black, .5);
````

### Material Version 2

#### MaterialV2 Layout

![material-v2](https://user-images.githubusercontent.com/45764088/50648927-2954c880-0f85-11e9-8765-9fd5484a6ccf.png)

#### MaterialV2 Code

````scss
$switch-size: 6em;

$switch-track-size: 3em;
$switch-container-padding-x: 2px;

$switch-on-bg: $accent;

$switch-on-hovered-bg: lighten( $accent, 8);

$switch-on-hovered-bg: lighten( $accent, 8);

$switch-on-handle-bg: white;
$switch-on-handle-shadow: null;

$switch-off-handle-bg: white;
````

### Material Version 3

#### MaterialV3 Layout

![material-v3](https://user-images.githubusercontent.com/45764088/50648929-2bb72280-0f85-11e9-8a3e-0d17aea916b1.png)

#### MaterialV3 Code

````scss
$switch-size: 6em;

$switch-track-size: 3em;
$switch-container-padding-x: 2px;

$switch-label-display: inline;
$switch-label-outer-spacing: 8px;
$switch-label-text-transform: capitalize;

$switch-on-bg: $accent;

$switch-on-focused-bg: lighten( $accent, 8);

$switch-on-hovered-bg: lighten( $accent, 8);

$switch-on-handle-bg: white;
$switch-on-handle-shadow: null;

$switch-off-handle-bg: white;
````

## Bootstrap Theme

### Bootstrap Layout

![bootstrap-default](https://user-images.githubusercontent.com/45764088/50649409-7ab18780-0f86-11e9-8f59-24ead054b7aa.png)

### Bootstrap Version 1

#### BootstrapV1 Layout

![bootstrap-v1](https://user-images.githubusercontent.com/45764088/50649411-7be2b480-0f86-11e9-97fa-01924a1c6391.png)


#### BootstrapV1 Code

````scss
$switch-label-display: inline;
$switch-label-text-transform: capitalize;

$switch-container-shadow: inset 0 0 0 1px darken($button-bg, 7);
$switch-container-focused-shadow: none;

$switch-on-bg: white;
$switch-on-text: $text-color;
$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-on-hovered-bg: white;

$switch-on-handle-bg: $accent;

$switch-on-handle-hovered-bg: darken($accent, 8);

$switch-off-bg: white;
$switch-off-text: $text-color;
$switch-off-border: darken($button-bg, 7);
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-off-hovered-bg: white;

$switch-off-handle-bg: $button-bg;

$switch-off-handle-hovered-bg: darken($button-bg, 8);
````

### Bootstrap Version 2

#### BootstrapV2 Layout

![bootstrap-v2](https://user-images.githubusercontent.com/45764088/50649415-7d13e180-0f86-11e9-8f37-888ce181ca2e.png)

#### BootstrapV2 Code

````scss
$switch-container-padding-x: 1px;

$switch-handle-size: 2.5em;

$switch-label-display: inline;
$switch-label-text-transform: capitalize;

$switch-container-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1);
$switch-container-focused-shadow: none;

$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-on-hovered-bg: darken($accent, 8);
$switch-on-hovered-text: white;

$switch-on-handle-bg: $button-bg;

$switch-on-handle-hovered-bg: darken($button-bg, 8);

$switch-off-bg: white;
$switch-off-text: $text-color;
$switch-off-border: darken($button-bg, 7);
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-off-hovered-bg: white;

$switch-off-handle-bg: $button-bg;

$switch-off-handle-hovered-bg: darken($button-bg, 8);
````

### Bootstrap Version 3

#### BootstrapV3 Layout

![bootstrap-v3](https://user-images.githubusercontent.com/45764088/50649419-7e450e80-0f86-11e9-8675-55843ecefb8a.png)

#### BootstrapV3 Code

````scss
$switch-track-size: 2em;
$switch-container-padding-x: 0;

$switch-handle-size: 2.5em;

$switch-label-display: inline;
$switch-label-text-transform: capitalize;

$switch-container-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1);
$switch-container-focused-shadow: inset 0 0 0 3px lighten($accent, 25);

$switch-on-focused-shadow: false;

$switch-on-hovered-bg: darken($accent, 8);
$switch-on-hovered-text: white;

$switch-on-handle-bg: $button-bg;
$switch-on-handle-border: $button-bg;

$switch-on-handle-hovered-bg: darken($button-bg, 8);
$switch-on-handle-hovered-border: darken($button-bg, 8);

$switch-off-bg: white;
$switch-off-text: $text-color;
$switch-off-border: darken($button-bg, 7);

$switch-off-hovered-bg: white;

$switch-off-handle-bg: $button-bg;
$switch-off-handle-border: $button-bg;

$switch-off-handle-hovered-bg: darken($button-bg, 8);
$switch-off-handle-hovered-border: darken($button-bg, 8);
````

### Bootstrap Version 4

#### BootstrapV4 Layout

![bootstrap-v4](https://user-images.githubusercontent.com/45764088/50649421-7f763b80-0f86-11e9-90d9-b72d4b4563b3.png)

#### BootstrapV4 Code

````scss
$switch-border-radius: 0;

$switch-handle-border-radius: 0;
$switch-handle-border-width: 1px;

$switch-label-display: inline;
$switch-label-text-transform: capitalize;

$switch-container-shadow: inset 0 0 0 1px darken($button-bg, 7);
$switch-container-focused-shadow: none;

$switch-on-bg: white;
$switch-on-text: $text-color;
$switch-on-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-on-hovered-bg: white;

$switch-on-handle-bg: $accent;
$switch-on-handle-border: $switch-on-handle-bg;

$switch-on-handle-hovered-bg: darken($accent, 8);
$switch-on-handle-hovered-border: darken($switch-on-handle-hovered-bg, 2);

$switch-off-bg: white;
$switch-off-text: $text-color;
$switch-off-border: darken($button-bg, 7);
$switch-off-focused-shadow: 0 0 0 3px rgba($accent, 0.5);

$switch-off-hovered-bg: white;

$switch-off-handle-bg: $button-bg;
$switch-off-handle-border: $switch-off-handle-bg;

$switch-off-handle-hovered-bg: darken($button-bg, 8);
$switch-off-handle-hovered-border: darken($switch-off-handle-hovered-bg, 2);
````

### Bootstrap Version 5

#### BootstrapV5 Layout

![bootstrap-v5](https://user-images.githubusercontent.com/45764088/50649428-813fff00-0f86-11e9-9801-5136b2213adf.png)

#### BootstrapV5 Code

````scss
$switch-label-display: inline;
$switch-label-text-transform: capitalize;
````
