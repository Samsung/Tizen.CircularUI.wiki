# API table

## ActionButtonItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | IsEnableProperty                                               |        | 0          |
| StaticField | BindableProperty  | IsVisibleProperty                                              |        | 0          |
| Property    | Boolean           | IsEnable                                                       | tested | 2          |
| Property    | Boolean           | IsVisible                                                      | tested | 2          |

## Check

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | DisplayStyleProperty                                           | tested | 3          |
| Property    | CheckDisplayStyle | DisplayStyle                                                   | tested | 1          |

## CircleDateTimeSelector

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | MarkerColorProperty                                            |        | 0          |
| StaticField | BindableProperty  | ValueTypeProperty                                              | tested | 1          |
| StaticField | BindableProperty  | DateTimeProperty                                               |        | 0          |
| StaticField | BindableProperty  | MaximumDateProperty                                            | tested | 1          |
| StaticField | BindableProperty  | MinimumDateProperty                                            | tested | 1          |
| StaticField | BindableProperty  | IsVisibleOfYearProperty                                        |        | 0          |
| StaticField | BindableProperty  | IsVisibleOfMonthProperty                                       |        | 0          |
| StaticField | BindableProperty  | IsVisibleOfDateProperty                                        | tested | 1          |
| StaticField | BindableProperty  | IsVisibleOfHourProperty                                        |        | 0          |
| StaticField | BindableProperty  | IsVisibleOfMinuteProperty                                      |        | 0          |
| StaticField | BindableProperty  | IsVisibleOfAmPmProperty                                        |        | 0          |
| Property    | Color             | MarkerColor                                                    |        | 0          |
| Property    | DateTimeType      | ValueType                                                      |        | 0          |
| Property    | DateTime          | DateTime                                                       |        | 0          |
| Property    | DateTime          | MaximumDate                                                    |        | 0          |
| Property    | DateTime          | MinimumDate                                                    |        | 0          |
| Property    | Boolean           | IsVisibleOfYear                                                |        | 0          |
| Property    | Boolean           | IsVisibleOfMonth                                               |        | 0          |
| Property    | Boolean           | IsVisibleOfDate                                                |        | 0          |
| Property    | Boolean           | IsVisibleOfHour                                                |        | 0          |
| Property    | Boolean           | IsVisibleOfMinute                                              |        | 0          |
| Property    | Boolean           | IsVisibleOfAmPm                                                |        | 0          |

## CircleListView

There are no newly defined members in this type.

## CirclePage

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | ActionButtonProperty                                           | tested | 40         |
| StaticField | BindableProperty  | RotaryFocusTargetNameProperty                                  | tested | 52         |
| StaticField | BindableProperty  | RotaryFocusObjectProperty                                      | tested | 19         |
| Property    | IList`1           | CircleSurfaceItems                                             | tested | 26         |
| Property    | ActionButtonItem  | ActionButton                                                   | tested | 4          |
| Property    | IRotaryFocusable  | RotaryFocusObject                                              | tested | 2          |
| Property    | String            | RotaryFocusTargetName                                          |        | 0          |
| Method      | Void              | OnBindingContextChanged( )                                     |        | 0          |

## CirclePageNotFoundException

There are no newly defined members in this type.

## CircleProgressBarSurfaceItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | ValueProperty                                                  | tested | 3          |
| Property    | Double            | Value                                                          |        | 0          |

## CircleScrollView

There are no newly defined members in this type.

## CircleSliderSurfaceItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | MinimumProperty                                                | tested | 3          |
| StaticField | BindableProperty  | MaximumProperty                                                | tested | 3          |
| StaticField | BindableProperty  | IncrementProperty                                              | tested | 3          |
| StaticField | BindableProperty  | ValueProperty                                                  | tested | 3          |
| Property    | Double            | Minimum                                                        |        | 0          |
| Property    | Double            | Maximum                                                        |        | 0          |
| Property    | Double            | Value                                                          |        | 0          |
| Property    | Double            | Increment                                                      |        | 0          |

## CircleStackLayout

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Method      | Void              | LayoutChildren( Double x Double y Double width Double height ) |        | 0          |
| Method      | SizeRequest       | OnMeasure( Double widthConstraint Double heightConstraint )    |        | 0          |

## CircleStepper

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | MarkerColorProperty                                            | tested | 10         |
| StaticField | BindableProperty  | MarkerLineWidthProperty                                        |        | 0          |
| StaticField | BindableProperty  | LabelFormatProperty                                            |        | 0          |
| Property    | Color             | MarkerColor                                                    |        | 0          |
| Property    | Int32             | MarkerLineWidth                                                |        | 0          |
| Property    | String            | LabelFormat                                                    |        | 0          |

## CircleSurfaceEffectBehavior

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | IRotaryFocusable  | RotaryFocusObject                                              |        | 0          |
| Property    | String            | RotaryFocusTargetName                                          | tested | 1          |
| Method      | Void              | OnAttachedTo( Page page )                                      |        | 0          |
| Method      | Void              | OnDetachingFrom( Page page )                                   |        | 0          |

## CircleSurfaceItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | BackgroundAngleProperty                                        |        | 0          |
| StaticField | BindableProperty  | BackgroundAngleOffsetProperty                                  |        | 0          |
| StaticField | BindableProperty  | BackgroundColorProperty                                        | tested | 3          |
| StaticField | BindableProperty  | BackgroundLineWidthProperty                                    | tested | 3          |
| StaticField | BindableProperty  | BackgroundRadiusProperty                                       | tested | 3          |
| StaticField | BindableProperty  | BarAngleProperty                                               |        | 0          |
| StaticField | BindableProperty  | BarAngleOffsetProperty                                         |        | 0          |
| StaticField | BindableProperty  | BarAngleMaximumProperty                                        |        | 0          |
| StaticField | BindableProperty  | BarAngleMinimumProperty                                        |        | 0          |
| StaticField | BindableProperty  | BarColorProperty                                               | tested | 3          |
| StaticField | BindableProperty  | BarLineWidthProperty                                           | tested | 3          |
| StaticField | BindableProperty  | BarRadiusProperty                                              | tested | 3          |
| StaticField | BindableProperty  | IsVisibleProperty                                              | tested | 3          |
| StaticField | BindableProperty  | IsEnabledProperty                                              |        | 0          |
| Property    | Double            | BackgroundAngle                                                |        | 0          |
| Property    | Double            | BackgroundAngleOffset                                          |        | 0          |
| Property    | Color             | BackgroundColor                                                | tested | 1          |
| Property    | Int32             | BackgroundLineWidth                                            |        | 0          |
| Property    | Double            | BackgroundRadius                                               |        | 0          |
| Property    | Double            | BarAngle                                                       |        | 0          |
| Property    | Double            | BarAngleOffset                                                 |        | 0          |
| Property    | Double            | BarAngleMaximum                                                |        | 0          |
| Property    | Double            | BarAngleMinimum                                                |        | 0          |
| Property    | Color             | BarColor                                                       | tested | 1          |
| Property    | Int32             | BarLineWidth                                                   | tested | 1          |
| Property    | Double            | BarRadius                                                      | tested | 1          |
| Property    | Boolean           | IsVisible                                                      | tested | 1          |
| Property    | Boolean           | IsEnabled                                                      |        | 0          |

## CircleToolbarItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | SubTextProperty                                                |        | 0          |
| Property    | String            | SubText                                                        |        | 0          |

## ContextPopupEffectBehavior

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | AcceptTextProperty                                             | tested | 1          |
| StaticField | BindableProperty  | AcceptCommandProperty                                          | tested | 1          |
| StaticField | BindableProperty  | AcceptCommandParameterProperty                                 |        | 0          |
| StaticField | BindableProperty  | CancelTextProperty                                             | tested | 1          |
| StaticField | BindableProperty  | CancelCommandProperty                                          | tested | 1          |
| StaticField | BindableProperty  | CancelCommandParameterProperty                                 |        | 0          |
| StaticField | BindableProperty  | VisibilityProperty                                             | tested | 1          |
| StaticField | BindableProperty  | PositionOptionProperty                                         | tested | 1          |
| StaticField | BindableProperty  | OffsetProperty                                                 |        | 0          |
| Property    | String            | AcceptText                                                     |        | 0          |
| Property    | ICommand          | AcceptCommand                                                  |        | 0          |
| Property    | Object            | AcceptCommandParameter                                         |        | 0          |
| Property    | String            | CancelText                                                     |        | 0          |
| Property    | ICommand          | CancelCommand                                                  |        | 0          |
| Property    | Object            | CancelCommandParameter                                         |        | 0          |
| Property    | Boolean           | Visibility                                                     |        | 0          |
| Property    | PositionOption    | PositionOption                                                 |        | 0          |
| Property    | Point             | Offset                                                         |        | 0          |
| Method      | Void              | OnAttachedTo( View view )                                      |        | 0          |
| Method      | Void              | OnDetachingFrom( View view )                                   |        | 0          |

## ICircleSurfaceItem

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Boolean           | IsVisible                                                      |        | 0          |

## IInformationPopup

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Boolean           | IsProgressRunning                                              |        | 0          |
| Property    | MenuItem          | BottomButton                                                   |        | 0          |
| Property    | String            | Title                                                          |        | 0          |
| Property    | String            | Text                                                           |        | 0          |
| Method      | Void              | Show( )                                                        |        | 0          |
| Method      | Void              | Dismiss( )                                                     |        | 0          |
| Event       | EventHandler      | BackButtonPressed                                              |        | 0          |

## IndexPage

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Method      | ContentPage       | CreateDefault( Object item )                                   |        | 0          |

## InformationPopup

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | IsProgressRunningProperty                                      |        | 0          |
| StaticField | BindableProperty  | TitleProperty                                                  |        | 0          |
| StaticField | BindableProperty  | TextProperty                                                   |        | 0          |
| StaticField | BindableProperty  | BottomButtonProperty                                           |        | 0          |
| Property    | Boolean           | IsProgressRunning                                              | tested | 1          |
| Property    | String            | Title                                                          | tested | 2          |
| Property    | String            | Text                                                           | tested | 4          |
| Property    | MenuItem          | BottomButton                                                   | tested | 2          |
| Method      | Void              | Show( )                                                        | tested | 4          |
| Method      | Void              | Dismiss( )                                                     | tested | 6          |
| Event       | EventHandler      | BackButtonPressed                                              | tested | 4          |

## IRotaryFocusable

There are no newly defined members in this type.

## IRotaryEventReceiver

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Method      | Void              | Rotate( RotaryEventArgs args )                                 |        | 0          |

## IToast

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Int32             | Duration                                                       |        | 0          |
| Property    | String            | Text                                                           |        | 0          |
| Property    | FileImageSource   | Icon                                                           |        | 0          |
| Method      | Void              | Show( )                                                        |        | 0          |
| Method      | Void              | Dismiss( )                                                     |        | 0          |

## ITwoButtonPopup

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | View              | Content                                                        |        | 0          |
| Property    | MenuItem          | FirstButton                                                    |        | 0          |
| Property    | MenuItem          | SecondButton                                                   |        | 0          |
| Property    | String            | Title                                                          |        | 0          |
| Property    | String            | Text                                                           |        | 0          |
| Method      | Void              | Show( )                                                        |        | 0          |
| Method      | Void              | Dismiss( )                                                     |        | 0          |
| Event       | EventHandler      | BackButtonPressed                                              |        | 0          |

## Movement

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | HourHandProperty                                               | tested | 1          |
| StaticField | BindableProperty  | MinuteHandProperty                                             | tested | 1          |
| StaticField | BindableProperty  | SecondHandProperty                                             | tested | 1          |
| StaticField | BindableProperty  | ShaftPositionProperty                                          | tested | 3          |
| Property    | View              | HourHand                                                       |        | 0          |
| Property    | View              | MinuteHand                                                     |        | 0          |
| Property    | View              | SecondHand                                                     |        | 0          |
| Property    | Point             | ShaftPosition                                                  |        | 0          |

## PopupEntry

There are no newly defined members in this type.

## Radio

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | ValueProperty                                                  | tested | 4          |
| StaticField | BindableProperty  | IsSelectedProperty                                             | tested | 2          |
| StaticField | BindableProperty  | GroupNameProperty                                              | tested | 4          |
| Property    | String            | Value                                                          | tested | 2          |
| Property    | String            | GroupName                                                      | tested | 1          |
| Property    | Boolean           | IsSelected                                                     | tested | 1          |
| Event       | EventHandler`1    | Selected                                                       | tested | 4          |

## RotaryEventArgs

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Boolean           | IsClockwise                                                    | tested | 3          |

## SelectedEventArgs

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Boolean           | Value                                                          | tested | 2          |

## Toast

There are no newly defined members in this type.

## ToastProxy

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| Property    | Int32             | Duration                                                       |        | 0          |
| Property    | String            | Text                                                           |        | 0          |
| Property    | FileImageSource   | Icon                                                           |        | 0          |
| Method      | Void              | Dismiss( )                                                     |        | 0          |
| Method      | Void              | Show( )                                                        |        | 0          |

## TwoButtonPage

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | FirstButtonProperty                                            | tested | 6          |
| StaticField | BindableProperty  | SecondButtonProperty                                           | tested | 6          |
| StaticField | BindableProperty  | OverlapProperty                                                | tested | 4          |
| Property    | Boolean           | Overlap                                                        | tested | 3          |
| Property    | MenuItem          | FirstButton                                                    | tested | 3          |
| Property    | MenuItem          | SecondButton                                                   | tested | 3          |

## TwoButtonPopup

| Category    | Type              | Name                                                           | Tested | References |
| ----------- | ----------------- | -------------------------------------------------------------- | ------ | ---------- |
| StaticField | BindableProperty  | ContentProperty                                                |        | 0          |
| StaticField | BindableProperty  | TitleProperty                                                  |        | 0          |
| StaticField | BindableProperty  | TextProperty                                                   |        | 0          |
| StaticField | BindableProperty  | FirstButtonProperty                                            |        | 0          |
| StaticField | BindableProperty  | SecondButtonProperty                                           |        | 0          |
| Property    | View              | Content                                                        | tested | 1          |
| Property    | String            | Title                                                          | tested | 2          |
| Property    | String            | Text                                                           | tested | 1          |
| Property    | MenuItem          | FirstButton                                                    | tested | 3          |
| Property    | MenuItem          | SecondButton                                                   | tested | 3          |
| Method      | Void              | Show( )                                                        | tested | 2          |
| Method      | Void              | Dismiss( )                                                     | tested | 6          |
| Event       | EventHandler      | BackButtonPressed                                              | tested | 2          |
----

## API Cross references

### ActionButtonItem.IsEnable
 - WearableUIGallery.TC.TCActionButton / Void OnClickEnable(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCActionButton / Void OnClickEnable(System.Object, System.EventArgs)

### ActionButtonItem.IsVisible
 - WearableUIGallery.TC.TCActionButton / Void OnClickVisible(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCActionButton / Void OnClickVisible(System.Object, System.EventArgs)

### Check.DisplayStyleProperty
 - WearableUIGallery.TC.TCCheck / Void InitializeComponent()
 - WearableUIGallery.TC.TCCheck / Void InitializeComponent()
 - WearableUIGallery.TC.TCCheck / Void InitializeComponent()

### Check.DisplayStyle
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### CircleDateTimeSelector.ValueTypeProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()

### CircleDateTimeSelector.MaximumDateProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()

### CircleDateTimeSelector.MinimumDateProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()

### CircleDateTimeSelector.IsVisibleOfDateProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()

### CirclePage.ActionButtonProperty
 - WearableUIGallery.TC.TCActionButton / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.ActionButtonItem get_ActionButton()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_ActionButton(Tizen.Wearable.CircularUI.Forms.ActionButtonItem)

### CirclePage.RotaryFocusTargetNameProperty
 - WearableUIGallery.App / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleListView / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleScroller / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleStepper / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleStepper2 / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleStepper3 / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleStepper4 / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCCircleStepperList / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCIRotaryEventReceiver / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCRadioGroup / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCRadioList / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)
 - WearableUIGallery.TC.TCViewCell / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / System.String get_RotaryFocusTargetName()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void set_RotaryFocusTargetName(System.String)

### CirclePage.RotaryFocusObjectProperty
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Tizen.Wearable.CircularUI.Forms.IRotaryFocusable get_RotaryFocusObject()

### CirclePage.CircleSurfaceItems
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()
 - Tizen.Wearable.CircularUI.Forms.CirclePage / Void OnBindingContextChanged()

### CirclePage.ActionButton
 - WearableUIGallery.TC.TCActionButton / Void OnClickEnable(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCActionButton / Void OnClickEnable(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCActionButton / Void OnClickVisible(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCActionButton / Void OnClickVisible(System.Object, System.EventArgs)

### CirclePage.RotaryFocusObject
 - WearableUIGallery.TC.TCRotaryFocus / Void .ctor()
 - WearableUIGallery.TC.<>c__DisplayClass3_0 / Void <.ctor>b__0()

### CircleProgressBarSurfaceItem.ValueProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### CircleSliderSurfaceItem.MinimumProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSliderSurfaceItem.MaximumProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSliderSurfaceItem.IncrementProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSliderSurfaceItem.ValueProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleStepper.MarkerColorProperty
 - WearableUIGallery.TC.TCCircleStepper / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper2 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper2 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper2 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper3 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper3 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper3 / Void InitializeComponent()
 - WearableUIGallery.TC.TCCircleStepper4 / Void InitializeComponent()

### CircleSurfaceEffectBehavior.RotaryFocusTargetName
 - WearableUIGallery.TC.TCListAppender / Void InitializeComponent()

### CircleSurfaceItem.BackgroundColorProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.BackgroundLineWidthProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.BackgroundRadiusProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.BarColorProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.BarLineWidthProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.BarRadiusProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCRotaryFocus / Void InitializeComponent()

### CircleSurfaceItem.IsVisibleProperty
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()
 - WearableUIGallery.TC.TCCirclePage / Void InitializeComponent()

### CircleSurfaceItem.BackgroundColor
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### CircleSurfaceItem.BarColor
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### CircleSurfaceItem.BarLineWidth
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### CircleSurfaceItem.BarRadius
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### CircleSurfaceItem.IsVisible
 - WearableUIGallery.TC.TCSurfaceItems / Void OnClick(System.Object, System.EventArgs)

### ContextPopupEffectBehavior.AcceptTextProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### ContextPopupEffectBehavior.AcceptCommandProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### ContextPopupEffectBehavior.CancelTextProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### ContextPopupEffectBehavior.CancelCommandProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### ContextPopupEffectBehavior.VisibilityProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### ContextPopupEffectBehavior.PositionOptionProperty
 - WearableUIGallery.TC.TCConfirm / Void InitializeComponent()

### InformationPopup.IsProgressRunning
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()

### InformationPopup.Title
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()

### InformationPopup.Text
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCPerformance / Void StopCheckFps(System.Object, System.EventArgs)

### InformationPopup.BottomButton
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()

### InformationPopup.Show( )
 - WearableUIGallery.TC.TCInformationPopup / Void OnButton1Clicked(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCInformationPopup / Void OnButton2Clicked(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCInformationPopup / Void OnButton3Clicked(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCPerformance / Void StopCheckFps(System.Object, System.EventArgs)

### InformationPopup.Dismiss( )
 - WearableUIGallery.TC.TCInformationPopup / Void <.ctor>b__3_0(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCInformationPopup / Void <.ctor>b__3_4()
 - WearableUIGallery.TC.TCInformationPopup / Void <.ctor>b__3_1(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCInformationPopup / Void <.ctor>b__3_2(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCInformationPopup / Void <.ctor>b__3_3(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCPerformance / Void <.ctor>b__17_0(System.Object, System.EventArgs)

### InformationPopup.BackButtonPressed
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCInformationPopup / Void .ctor()
 - WearableUIGallery.TC.TCPerformance / Void .ctor()

### Movement.HourHandProperty
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()

### Movement.MinuteHandProperty
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()

### Movement.SecondHandProperty
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()

### Movement.ShaftPositionProperty
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()
 - WearableUIGallery.TC.TCMovement / Void InitializeComponent()

### Radio.ValueProperty
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.<InitializeComponent>_anonXamlCDataTemplate_10 / System.Object LoadDataTemplate()

### Radio.IsSelectedProperty
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.<InitializeComponent>_anonXamlCDataTemplate_10 / System.Object LoadDataTemplate()

### Radio.GroupNameProperty
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.<InitializeComponent>_anonXamlCDataTemplate_10 / System.Object LoadDataTemplate()

### Radio.Value
 - WearableUIGallery.TC.TCRadio / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)
 - WearableUIGallery.TC.TCRadioGroup / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)

### Radio.GroupName
 - WearableUIGallery.TC.TCRadioGroup / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)

### Radio.IsSelected
 - WearableUIGallery.TC.TCRadioGroup / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)

### Radio.Selected
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.TCRadio / Void InitializeComponent()
 - WearableUIGallery.TC.<InitializeComponent>_anonXamlCDataTemplate_10 / System.Object LoadDataTemplate()

### RotaryEventArgs.IsClockwise
 - WearableUIGallery.TC.TCIRotaryEventReceiver / Void Rotate(Tizen.Wearable.CircularUI.Forms.RotaryEventArgs)
 - WearableUIGallery.TC.RotaryFocusImage / Void Rotate(Tizen.Wearable.CircularUI.Forms.RotaryEventArgs)
 - WearableUIGallery.TC.RotaryFocusProxy / Void Rotate(Tizen.Wearable.CircularUI.Forms.RotaryEventArgs)

### SelectedEventArgs.Value
 - WearableUIGallery.TC.TCRadio / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)
 - WearableUIGallery.TC.TCRadio / Void OnSelected(System.Object, Tizen.Wearable.CircularUI.Forms.SelectedEventArgs)

### TwoButtonPage.FirstButtonProperty
 - WearableUIGallery.TC.TCListAppender / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Xamarin.Forms.MenuItem get_FirstButton()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_FirstButton(Xamarin.Forms.MenuItem)
 - WearableUIGallery.TC.TCTwoButtonPage / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Xamarin.Forms.MenuItem get_FirstButton()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_FirstButton(Xamarin.Forms.MenuItem)

### TwoButtonPage.SecondButtonProperty
 - WearableUIGallery.TC.TCListAppender / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Xamarin.Forms.MenuItem get_SecondButton()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_SecondButton(Xamarin.Forms.MenuItem)
 - WearableUIGallery.TC.TCTwoButtonPage / Void InitializeComponent()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Xamarin.Forms.MenuItem get_SecondButton()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_SecondButton(Xamarin.Forms.MenuItem)

### TwoButtonPage.OverlapProperty
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Boolean get_Overlap()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_Overlap(Boolean)
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Boolean get_Overlap()
 - Tizen.Wearable.CircularUI.Forms.TwoButtonPage / Void set_Overlap(Boolean)

### TwoButtonPage.Overlap
 - WearableUIGallery.TC.TCTwoButtonPage / Void ToggleOverlap(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void ToggleOverlap(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void ToggleOverlap(System.Object, System.EventArgs)

### TwoButtonPage.FirstButton
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove1(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove1(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove1(System.Object, System.EventArgs)

### TwoButtonPage.SecondButton
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove2(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove2(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPage / Void OnRemove2(System.Object, System.EventArgs)

### TwoButtonPopup.Content
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### TwoButtonPopup.Title
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### TwoButtonPopup.Text
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### TwoButtonPopup.FirstButton
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### TwoButtonPopup.SecondButton
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()

### TwoButtonPopup.Show( )
 - WearableUIGallery.TC.TCTwoButtonPopup / Void OnButton1Clicked(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPopup / Void OnButton2Clicked(System.Object, System.EventArgs)

### TwoButtonPopup.Dismiss( )
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_5()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_6()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_1(System.Object, System.EventArgs)
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_7()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_8()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void <.ctor>b__2_2(System.Object, System.EventArgs)

### TwoButtonPopup.BackButtonPressed
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()
 - WearableUIGallery.TC.TCTwoButtonPopup / Void .ctor()


----

This document was created at https://github.com/idkiller/UsageRateTool.git
