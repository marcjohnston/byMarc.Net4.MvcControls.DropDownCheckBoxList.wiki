Revision History

2017.802.1
- The control now wraps the byMarc.JS.dropDownCheckBoxList control.  Please refer to the byMarc.JS.dropDownCheckBoxList component for updated details.

2017.728.1
- The control now only uses a single element for the drop-down button.
- The drop-down button now uses a CSS style to specify the image.  This allows the application to override the image.
- The down-down button now specifies multiple class names for the drop-down button depending on the current state of the control.  This allows the application to specify different images for different mode.  The modes supported are:
    - byMarc-ddcbl-button-collapsed - when the control is collapsed
    - byMarc-ddcbl-button-expanded - when the control is expanded
    - byMarc-ddcbl-button-collapsed-all - when the control is collapsed and all select list items are selected
    - byMarc-ddcbl-button-collapsed-some - when the control is collapsed and some select list items are selected
    - byMarc-ddcbl-button-collapsed-none - when the control is collapsed and no select list items are selected
    - byMarc-ddcbl-button-expanded-all - when the control is expanded and all select list items are selected
    - byMarc-ddcbl-button-expanded-some - when the control is expanded and some select list items are selected
    - byMarc-ddcbl-button-expanded-none - when the control is expanded and no select list items are selected
    - byMarc-ddcbl-button-all - when all of the select list items are selected
    - byMarc-ddcbl-button-some - when some of the select list items are selected
    - byMarc-ddcbl-button-none - when none of the select list items are selected
    - byMarc-ddcbl-button-collapsed-notAll - when the control is collapsed and either none or some of the select list items are selected
    - byMarc-ddcbl-button-collapsed-notSome - when the control is collapsed and either all or none of the select list items are selected
    - byMarc-ddcbl-button-collapsed-notNone - when the control is collapsed and either all of some of the select list items are selected
    - byMarc-ddcbl-button-expanded-notAll - when the control is expanded and either none or some of the select list items are selected
    - byMarc-ddcbl-button-expanded-notSome - when the control is expanded and either all or none of the select list items are selected
    - byMarc-ddcbl-button-expanded-notNone - when the control is expanded and either all of some of the select list items are selected
    - byMarc-ddcbl-button-notAll - when either none or some of the select list items are selected
    - byMarc-ddcbl-button-notSome - when either all or none of the select list items are selected
    - byMarc-ddcbl-button-notSone - when either all of some of the select list items are selected
- The data variable now has a isCollapsed property that indicates when the control is collapsed or expanded.
- The data variable now has a allSelected property that indicates whether or not all select list items are selected.
- The data variable now has a noneSelected property that indicates whether or not no select list items are selected.

2017.727.2
- All DOM scanning for elements by ID or name has been removed.  Instances of all referenced elements are now stored in the data variable.  All calls to the getElementById and getElementByName methods have been removed.  This significantly improves the performance for screens with a lot of elements.  As a result, no controls have the ID attribute set.  This also reduces the amount of javascript code.
- The byMarc-ddcbl-selectAllInput CSS style was merged with the byMarc-ddcbl-checkbox CSS style and removed.
- The data variable now has an okButtonElement property that references the ok button.
- The data variable now has an cancelButtonElement property that references the cancel button.
- The createDropDownCheckBoxList method now accepts a one of two properties that allows it to append the control to an existing item in the DOM.
    - If the containerElementName has a string value, the a getElementById call will be used to retrieve an element from the DOM.  The retrieved element reference will be stored in the containerElement property.  Any existing value in the containerElement will be clobbered.  If the value is null, this step will be skipped.
    - If the containerElement property has a value, the drop-down checkbox list control will be appended as a child to it.
- The data variable now has an element property that references the parent element containing the drop-down checkbox list control.
- The data variable now has an selectAllElement property that references the (Select All) checkbox.
- The data variable now has an dropDownTableRow property that references the table row (TR) element that is used to implement the drop-down.
- The data variable now has an buttonElement property that references the drop-down button.
- The data variable now has an displayElement property that references the element that displays the user text.
- The data variable now has an inputElement property that references the element that hidden input that stores the current value of the control.

2017.727.1
- The autoSort feature has been moved from MVC to javascript.
- A bug in the creation of the select list items using the value property for text has been fixed.

2017.725.2
- The entire DOM is now created using javascript.
- C# values are now passed to javascript via Json.

2017.723.2
- Input box border color changed from black to dark grey.
- Drop down div border color changed from black to dark grey.
- Variables and parameters consolidated into a single anonymous object.
- Fixed defect with noSelectionsText and allSelectionsText options.

2017.725.2
- The control now uses javascript to create the entire DOM. Json is now used to encode the C# data into javascript.  Performance improvements to follow.

2017.723.1
- Fixed defect with initial value having additional delimiter.
- Assembly version number corrected.

2017.722.1
- Click outside is now considered a cancel operation that restores the selection.  
- Converted the htmlAttributes parameter into an anonymous class of options.  This will help to ensure backwards compatibility when adding new features.
- Deprecated the defaultText option as it has been replaced by the noSelectionText option.  The option has been maintained for backwards compatibility.
- Added noSelectionText option.
- Added allSelectionText option.
- Added allowNoSelection option.  This option disables the Ok button and applies a different css style when there are no items selected.
- Fixed bug that caused the Select All checkbox to be out of synch during cancellation.

2017.722.3
- A bug fix for the click outside collapse feature was fixed.

2017.721.2 (deprecated)
- Clicking outside of the drop down now collapses the drop down.
- JavaScript functions names now all have a byMarc_ddcbl prefix to prevent namespace collisions.
- CSS class names now all have a byMarc-ddcbl prefix to prevent namespace collisions.

2017.721.1 (breaking change)
- Added label element for the Select All item.  This now allows the clicking of the label to check and uncheck the Select All item.
- Separated the CSS styles.  A default set of CSS styles has been included.  If you are upgrading the package to the latest version, you will need to link the default style sheet or create your own.

<link href="~/Content/byMarc/DropDownCheckBoxList/byMarc.DropDownCheckBoxList.css" rel="stylesheet" />

Please see the documentation located here:<br>
[MSDN Documentation](https://marcjohnston.github.io/byMarc.Net4.MvcControls.DropDownCheckBoxList/)

Feel free to submit issues and bugs into the Issue tracker.

Contact:
marc-johnston@outlook.com
