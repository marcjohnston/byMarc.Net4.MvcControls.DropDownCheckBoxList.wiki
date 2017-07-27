Revision History

2017.727.2
- All DOM scanning for elements by ID or name has been removed.  Instances of all referenced elements are now stored in the data variable.  All calls to the getElementById and getElementByName methods have been removed.  This significantly improves the performance for screens with a lot of elements.  As a result, no controls have the ID attribute set.  This also reduces the amount of javascript code.
- The byMarc-ddcbl-selectAllInput CSS style was merged with the byMarc-ddcbl-checkbox CSS style and removed.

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
