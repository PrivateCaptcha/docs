---
title: Widget options
type: docs
captcha_scripts: true
---

Here's the minimal captcha field declaration:

```html {filename="index.html"}
<div class="private-captcha" data-sitekey="abcdef"></div>
```

Private Captcha widget is automatically initialized on all elements with `private-captcha` class name.

## Attributes

Apart from the required `sitekey` data attribute, the following _optional_ attributes are supported:

Attribute | Values | Description
--- | --- | ---
`data-start-mode` | `auto`, `click`, `load` | In `auto` mode (default) captcha widget starts solving captcha whenever parent form receives focus.
`data-debug` | `true` | When set to `true`, will show widget's internal state and print debug logs.
`data-solution-field` | `private-captcha-solution`, your value | Name of the hidden form field with captcha solution that has to be verified on the server side.
`data-eu` | `true` | When set to `true`, will make widget to use only EU endpoints for [EU-isolation]({{< relref "/docs/reference/eu-isolation.md" >}}).
`data-puzzle-endpoint` | `''` or your value | Endpoint to get captcha puzzle (override in case of self-hosting).
`data-display-mode` | `widget`, `popup`, `hidden` | How captcha widget will be shown. Defaults to `widget`. When hidden, you need to setup widget callbacks (see below).
`data-lang` | `en` | Captcha widget localization (defaults to `auto`)
`data-theme` | `light`, `dark`, `auto` | Widget theme (`light` is default, `auto` follows system theme)
`data-styles` | `{valid CSS}` | Overrides for host variables of the widget's web component, on top of theme.
`data-store-variable` | `{JS variable name}` | If present, attaches Captcha Object to the html element (helps with multiple widgets on a page)
`data-string-set` | `default` or `not-a-robot` | Switches set of strings (2 versions available: `"Click to verify"` and `"I am not a robot"`)

### Notes and examples

#### `data-start-mode`

- `auto` (puzzle is obtained and solving starts when parent form receives focus)
- `click` (puzzle and solving starts when user explicitly clicks the widget)
- `load` (puzzle and solving starts when the widget initializes/renders)

#### `data-display-mode`

- `widget` is the default display mode of captcha
- `popup` captcha widget appears _relative_ to the first parent that has a class `private-captcha-anchor`.
  > NOTE: `popup` style is recommended to use with `data-start-mode="click"` for security purposes
  ```html
  <form>
      <div class="private-captcha-anchor">
          <div class="private-captcha" data-sitekey="xyz"
               data-display-mode="popup" data-start-mode="click"></div>
      </div>
      <!-- ... -->
      <button type="button" onclick="window.privateCaptcha.autoWidget.execute()">Click me!</button>
  </form>
  ```

  {{< widgetpopup >}}

- `hidden` captcha widget is permanently hidden and you need to handle all callbacks yourself. [See example]({{< relref "/docs/tutorials/invisible-captcha.md" >}}).

#### `data-lang`

`data-lang` allows you to show widget localization in your own language. Translations are defined in the `widget/js/strings.js` [file](https://github.com/PrivateCaptcha/PrivateCaptcha/blob/main/widget/js/strings.js). If translation to your language is not there, feel free to contribute it.

> NOTE: by default `data-lang` attribute's value is `auto` which will attempt to get the current page language and fallback to English. If you want widget to have a static language, add this attribute.


{{% details title="List of currently supported languages" closed="true" %}}

- English (`en`)
- Deutsch (`de`)
- Español (`es`)
- Français (`fr`)
- Italiano (`it`)
- Nederlands (`nl`)
- Svenska (`sv`)
- Norsk (`no`)
- Polski (`pl`)
- Suomi (`fi`)
- Eesti (`et`)
- Українська (`uk`)
- Türkçe (`tr`)
- Magyar (`hu`)
- Български (`bg`)
- Čeština (`cs`)
- Dansk (`da`)
- Ελληνικά (`el`)
- Gaeilge (`ga`)
- Hrvatski (`hr`)
- Lietuvių (`lt`)
- Latviešu (`lv`)
- Malti (`mt`)
- Português (`pt`)
- Română (`ro`)
- Slovenčina (`sk`)
- Slovenščina (`sl`)
- Català (`ca`)
- Íslenska (`is`)
- Српски (ћирилица) (`sr`)

{{% /details %}}

Here's how to localize a widget:
```diff {filename="index.html"}
@@ -32,7 +32,7 @@
    <div class="private-captcha"
+       data-lang="de" 
        data-sitekey="xyz">
    </div>
```

{{< captchawidget lang=de widgetstyle="display: block; width: 350px;" >}}

#### `data-theme`

> TIP: Use theme toggle on this website to check how the widget will look like

`light` theme | `dark` theme | `auto` theme
--- | --- | ---
{{< captchawidget theme=light widgetstyle="font-size: 12px;" >}} | {{< captchawidget theme=dark widgetstyle="font-size: 12px;" >}} | {{< captchawidget theme=auto widgetstyle="font-size: 12px;" >}}

#### `data-styles`

<div class="pc-callout">
{{< callout >}}
  Check out [a collection of examples]({{< relref "/docs/tutorials/widget-customization.md" >}}) of widget customization using this attribute.
{{< /callout >}}
</div>

`data-styles` allows you to override some of the widget styles to better fit into your website's design, on top of `data-theme`. Example of override: `data-style="--border-radius: .75rem;"`.

The following variables support overrides (but in general are *not encouraged* to change).

Colors:

- `--dark-color`
- `--gray-color`
- `--pie-color`
- `--background-color`
- `--checkbox-background-color`
- `--checkbox-hover-color`
- `--checkbox-border-color`
- `--accent-color`
- `--warn-color`

Spacing:

- `--border-radius`
- `--widget-padding`
- `--logo-margin` (distance between logo and "Private Captcha" text)
- `--extra-spacing` (adds equal distance from sides and between checkbox and label)
- `--label-spacing` ("base" distance from checkbox and label)

Size:

- `--logo-size`
- `--control-size` (size of the checkbox and progress circle)

Additionally, you can change the following CSS properties:

- `--logo-direction` (`column` by default, can be set to `row` for "squished" widgets)
- `display` (defaults to `inline-block`, set to `block` together with `height: 100%;` to "stretch" widget)
- `font-size` (defaults to `1rem`, change to "scale" widget)

Check few ready-made examples of using these properties [here]({{< relref "/docs/tutorials/widget-customization.md" >}}).

#### `data-store-variable`

Captcha object, that is created from the widget configuration, provides a [number of APIs]({{< relref "/docs/reference/captcha-object.md" >}}).

If this is the only captcha widget on a page, you can access this object via `window.privateCaptcha.autoWidget`.

However, in case of multiple widgets, you can assign this attribute to a variable name and then access it as a field of the `HTMLElement`.

```html
<div class="private-captcha" data-sitekey="xyz"
    id="pcWidget" data-store-variable="_privateCaptcha"></div>
<!-- Used in the onclick -->
<button type="button" onclick="document.getElementById('pcWidget')._privateCaptcha.execute()">
    Submit
</button>
```

#### `data-string-set`

There're 2 string sets available:

- (default) Main label is `"Click to verify"`
- Main label is `"I am not a robot"`

You can switch between the two using an attribute `data-string-set="not-a-robot"` or via `stringSet` member of `setOptions` API of [explicit rendering](#explicit-rendering).

#### `data-state`

This is a read-only attribute that can have values `empty`, `error`, `loading`, `ready`, `inprogress`, `verified` and `invalid`. You can use it for CSS conditions.

#### `data-custom-detection-callback`

Private Captcha widget detects various automations out of the box, but you have an option to pass your own function to detect bots (alternatively, via `customDetectionCallback` option via JavaScript). If this function returns truthful value, on the backend in the [difficulty rules]({{< relref "docs/reference/rules.md#client-side-detection" >}}) you can match it with `Custom` value of "Client-side detection".

```html
<div class="private-captcha" data-sitekey="xyz" data-custom-detection-callback="detectCustom"></div>
<script>
    function detectCustom() {
        return true;
    }
</script>
```

## Events and Callbacks

Element, where `private-captcha` class is set, will receive various lifecycle events (alternative to [Callbacks](#callbacks)). All events receive a `detail` parameter with `widget` ([Captcha Object]({{< relref "/docs/reference/captcha-object.md" >}})) and `element` properties. As an alternative, you can set `data` attributes with JavaScript handlers (all callbacks receive a single argument which is the [Captcha Object]({{< relref "/docs/reference/captcha-object.md" >}}) itself).

Event | Callback | Description
--- | --- | ---
`privatecaptcha:init` | `data-init-callback` | Widget has received a new puzzle to solve (possibly after previous puzzle expiration).
`privatecaptcha:start` | `data-started-callback` | Captcha started solving the puzzle.
`privatecaptcha:finish` | `data-finished-callback` | Puzzle has been solved. You can use this callback to enable the form submit button.
`privatecaptcha:error` | `data-errored-callback` | Puzzle endpoint is not reachable or puzzle solving has failed
`privatecaptcha:reset` | `data-reset-callback` | Widget has been reset and requires a new puzzle to be solved

### Example

{{< tabs items="Callback,Event" >}}
{{< tab >}}
HTML:
```html {filename="index.html"}
<form>
    <div class="private-captcha" data-finished-callback="onCaptchaSolved">
    </div>
</form>
```
Javascript:
```javascript {filename="script.js"}
function onCaptchaSolved(widget) {
    console.log('Solved!');
}
```
{{< /tab >}}
{{< tab >}}
HTML:
```html {filename="index.html"}
<form>
    <div class="private-captcha" id="myCaptchaWidget">
    </div>
</form>
```
Javascript:
```javascript {filename="script.js"}
const captchaElement = document.getElementById('myCaptchaWidget');
captchaElement.addEventListener('privatecaptcha:finish', (event) => console.log(event.detail.element));
```
{{< /tab >}}
{{< /tabs >}}

## Explicit rendering

All the above assumed that when you include the JavaScript `privatecaptcha.js`, it automatically initializes all of the elements with CSS class `private-captcha`. However, it's possible to omit that and instead do it manually in JavaScript.

To achieve that, you need to add parameter `?render=explicit` to the script include:

```diff {filename="index.html"}
@@ -18,7 +18,13 @@
- <script src="https://cdn.{{< domain >}}/widget/js/privatecaptcha.js" defer></script>
+ <script src="https://cdn.{{< domain >}}/widget/js/privatecaptcha.js?render=explicit" defer></script>
```

Then, you can use function `privateCaptcha.render(htmlElement, options)` to explicitly render captcha widget. `options` parameter allows to set properties with the same names as data-attributes above, taking into account the [naming convention](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset).

## Unbranded widget

It is possible to use the standard widget, but without Private Captcha logo. For SaaS version that comes as an addon and for self-hosted version it comes with an Enterprise version.

In both cases you need to add an argument `branding` to the include of `privatecaptcha.js` script on your website. For SaaS version you will see a branding ID in every integration snippet and for self-hosted version you need to pass `none` instead of the ID.

```diff {filename="index.html"}
@@ -18,7 +18,13 @@
- <script defer src="https://cdn.{{< domain >}}/widget/js/privatecaptcha.js"></script>
+ <script defer src="https://cdn.{{< domain >}}/widget/js/privatecaptcha.js?branding=Bh78Ot69Du"></script>
```