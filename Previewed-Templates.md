- [Template Previews](#template-previews)
- [Preview Controls](#preview-controls)
- [Configuration Options](#configuration-options)

***

## Template Previews

Boneyard Template Tools modifies and extends the [`AbilityTemplate`](https://github.com/foundryvtt/dnd5e/blob/master/module/canvas/ability-template.mjs) class from the [DnD5e](https://github.com/foundryvtt/dnd5e/tree/master) system, which is a subclass of `MeasuredTemplate`. This class provides the `createPreview` method which can be called to create a live preview of template placement. This method is also made accessible through the global Template Tools API as `Boneyard.TemplateTools.preview`.


```js
    /**
     * Creates a live preview template from the `templateData` parameter, allowing updates
     * to its position, size, and rotation that can be viewed as changes are made. Left-clicking
     * on the canvas will place the template and return the newly generated document, a right-click
     * will cancel template placement.
     * @param {Object} templateData             The data from which to construct a measured template.
     * @param {number} [templateData.x]         If both an x and y value are defined, the template is generated at that position. If either 
     *                                          is missing, the template is generated at the mouse pointer's current position.
     * @param {number} [templateData.y]
     * @param {PreviewConfiguration} [config]   Options for previewing template placement.
     * @returns {MeasuredTemplate|undefined}
     */
    static async createPreview(templateData, config)
```
`templateData` must be valid data from which a `MeasuredTemplate` can be created.

## Preview Controls

While template placement is still being previewed the template's position will follow the mouse pointer. The mouse wheel can be used to rotate the template, and will resize the template if control is held. Holding shift while doing so will increase the rate the template is rotated or resized. 

Left-clicking on the canvas will place the template, right-clicking cancels placement. Holding right-click and dragging will pan the canvas without cancelling template placement.

## Configuration Options

Previewed templates can be moved, resized, and rotated. By default only resizing templates is locked and there are no restrictions on placement and rotation, but this behavior can be changed through configuration options passed as a parameter to `createPreview`.

```js
    /**
     * @typedef {Object} PreviewConfiguration
     * @property {number} [interval]                                Interval for grid snapping. An interval of 1 snaps to grid vertices only, 
     *                                                              an interval of 2 allows placement at the halfway point, and so on. An Interval 
     *                                                              of 0 does not snap to the grid.
     * @property {boolean} [lockPosition]                           Whether the template is allowed to move or not.
     * @property {{min: number, max: number}} [restrictPosition]    Restricts the template to being within a certain range of distance from its 
     *                                                              original position.
     * @property {boolean} [lockSize]                               Whether the template can be resized or not.
     * @property {{min: number, max: number}} [restrictSize]        Restricts the template's size to being within the specified range. Uses the 
     *                                                              canvas distance units.
     * @property {boolean} [lockRotation]                           Whether the template can be rotated or not.
     * @property {{min: number, max: number}} [restrictRotation]    Restricts the template's direction to being within the specified range. Values 
     *                                                              must fall between 0 and 360. If min is larger than max the allowed range starts 
     *                                                              at min and continues to 360, at which the direction wraps to 0, and continues to max.
     * @property {boolean} [rememberControlled]                     Whether to reselect the currently controlled tokens after previewing template 
     *                                                              placement is complete.
     */
```