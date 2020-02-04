## ShortCode Information
This plugin comes with 3 different plugins that each interact with the 3 different embeddable widgets that we provide.

## Cart ShortCode

This ShortCode outputs a cart button which will open your users cart within your page. This cart button also displays a number which corresponds with the items in the users cart.

![Cart Widget Display](https://s3.amazonaws.com/staticdn.narnoo.com/assets/cart-display.jpg)

```
[narnoo_cart_button]
```
#### ShortCode Properties

| **Option**  |  **Details**|
|------------|---|
|   `div` | <small>This the element ID where the widget will be rendered.</small> |
|   `label` | <small>Button label or caption</small> |
| `variant`  | <small> Default options are: `main`, `green` ,`blue` ,`orange` ,`navy` ,`yellow` ,`peach` ,`red` ,`beige` ,`cyan` ,`celadon` ,`brown` ,`cherry` ,`purple` ,`olive`</small> |
| `size` | <small>This attribute specifies the size of the button. Setting this attribute will change the height and padding of a button.</small>  |
| `expand` | <small>This attribute lets you specify how wide the button should be. By default, buttons are inline blocks, but setting this attribute will change the button to a full-width block element.</small>  |
| `fill` | <small>This attributes determines the background and border color of the button. By default, buttons have a solid background unless the button is inside of a toolbar, in which case it has a transparent background. Options are `clear`, `outline`, `default`</small>  |
| `cssClass` | <small>Additional classes to apply for custom CSS. If multiple classes are provided they should be separated by spaces.</small>  |

#### For detailed explanation
[Cart Widget Properties](https://github.com/Narnoocom/Narnoo-Embed-Widget-Guide/tree/master/widget-cart-buttons)

## Booking Button ShortCode

This ShortCode outputs a single button which will allow the user to select dates for live availability.

![Widget Booking Button](https://s3.amazonaws.com/staticdn.narnoo.com/assets/Booking-Button.jpg)

```
[narnoo_booking_button operator_id=123 booking_id=123]
```

#### ShortCode Properties

| **Option**  |  **Details**|
|------------|---|
|   `div` | <small>This the element ID where the widget will be rendered.</small> |
| `operator_id` | `**required**` <small>This is the widget `operator_id` to authorize for API request</small>  |
| `booking_id` | `**required**` <small>This is the widget `booking_id` to authorize for API request</small>  |
|   `label` | <small>Button label or caption</small> |
| `variant`  | <small> Default options are: `main`, `green` ,`blue` ,`orange` ,`navy` ,`yellow` ,`peach` ,`red` ,`beige` ,`cyan` ,`celadon` ,`brown` ,`cherry` ,`purple` ,`olive`</small> |
| `size` | <small>This attribute specifies the size of the button. Setting this attribute will change the height and padding of a button.</small>  |
| `expand` | <small>This attribute lets you specify how wide the button should be. By default, buttons are inline blocks, but setting this attribute will change the button to a full-width block element.</small>  |
| `fill` | <small>This attributes determines the background and border color of the button. By default, buttons have a solid background unless the button is inside of a toolbar, in which case it has a transparent background. Options are `clear`, `outline`, `default`</small>  |
| `cssClass` | <small>Additional classes to apply for custom CSS. If multiple classes are provided they should be separated by spaces.</small>  |

#### For detailed explanation
[Booking Button Properties](https://github.com/Narnoocom/Narnoo-Embed-Widget-Guide/blob/master/widget-booking-buttons/README.md)

## Booking Availability ShortCode

This ShortCode outputs detailed product options on the page.

![Widget Booking Display](https://s3.amazonaws.com/staticdn.narnoo.com/assets/widget-booking-display.jpg) 

```
[narnoo_booking operator_id=123 booking_id=123]
```

#### ShortCode Properties

| **Option**  |  **Details**|
|------------|---|
|   `div` | <small>This the element ID where the widget will be rendered.</small> |
| `operator_id` | `**required**`  <small>This is the widget `operator_id` to authorize for API request</small>  |
| `booking_id` | `**required**` <small>This is the widget `booking_id` to authorize for API request</small>  |
| `hide_datepicker` | <small>If `true`, widget will hide a datepicker as part of filtering. </small>  |
| `show_gallery` | <small>If `true`, widget will display a carousel of images or a featured image for additional display of information. </small>  |
| `show_pricing` | <small>If `true`, widget will display a list of selected product option prices </small>  |
| `maxWidth` | <small>Sets a maximum width on the Widget.</small>  |
| `variant`  | <small> Default options are: `main`, `green`, `blue`, `orange`, `navy` ,`yellow`, `peach`, `red`, `beige`, `cyan`, `celadon`, `brown`, `cherry`, `purple`, `olive`</small> |
| `button_label` | <small>This will render text to display in the button.</small>  |
| `button_size` | This attribute specifies the size of the button. Setting this attribute will change the height and padding of a button. |
| `button_variant` | <small> Default options are: `main`, `green` ,`blue` ,`orange` ,`navy` ,`yellow` ,`peach` ,`red` ,`beige` ,`cyan` ,`celadon` ,`brown` ,`cherry` ,`purple` ,`olive`</small>  |
| `button_expand` | <small>This attribute lets you specify how wide the button should be. By default, buttons are inline blocks, but setting this attribute will change the button to a full-width block element.</small>  |
| `button_fill` | <small>This attributes determines the background and border color of the button. By default, buttons have a solid background unless the button is inside of a toolbar, in which case it has a transparent background. Options are `clear`, `outline`, `default`</small>  |
| `datepicker_type` | <small>This attribute manages the date range selection options. Default is range. Options are `range`, `single`</small>  |
| `datepicker_postion` | <small>This attribute manages which side the date popup opens on in the widget. Default is left. Options are `left`, `center`,`right`</small>  |
| `datepicker_drops` | <small>This attribute manages which way the the date popup drops opens on in the widget. Default is down. Options are `down`, `up`</small>  |

#### For detailed explanation
[Booking Widget Properties](https://github.com/Narnoocom/Narnoo-Embed-Widget-Guide/blob/master/widget/README.md)