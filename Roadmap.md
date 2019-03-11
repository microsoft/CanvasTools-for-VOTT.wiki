# Canvas Tools V2 (Current)
## Selection modes
* Points
* Rect-copy (template)
* Polylines
* Polygons
* Make the rect-edges draggable
* _TODO: Merge the two-point rect-selection with the click and drag approach_

## Code/structure
* Wrap into npm package
* Package into one file (webpack)
* Refactor code-base (split/extract classes, organize folders, etc.)
* Wrap sample code into one Editor class
* Add tslining
* Add jsdocs (comments)
* _TODO: Add automated testing/building + CI process_
* _TODO: Fix Edge compatibility issues_

## Presentation/styling
* New presentation modes: freeze, toggle background
* Filters pipeline + basic filters
* Add toolbar UI + organize keyboard shortcuts
* _TODO: Update toggling backgroung UI/styles_

## Optimization
* Rewrite sorting regions to sort in-place
* _TODO: Align usage of requestAnimationFrame_
 
## Documentation & samples
* _TODO: Update docs_
* _TODO: Update sample_

# CanvasTools VNext (3+)
_Note: It is early ideation based on various request without specific timeframes defined and no prioritization done yet._

## Selection modes
* Simplify selection/tagging for small objects
* Lasso / pen (for image segmentation)
* 3D selection (Cube, Free skeleton)
* Pen support
* AI-assistant selection
* Timeline tagging (Video events)
* Audio-spectrum tagging
* "Image masks" to exclude zones from selection
* Masks generation (generate masks for regions (for image segmentation))

## Code/structure
* Add accessibility checks/fixes
* Add cross-browser support
* Add plugin system for selectors/regions, toolbar and filters
* Extract keyboard shortcuts management into a separate module/package
* Align/optimize styles (e.g., use css vars)
* Allow styles customization
* Add operations/commands history management (undo/redo) -- should be done on the app level
* Add endpoints for localization

## Presentation/styling
* Integrate video-player for video content?
* Rewrite filters with shaders/wasm + web workers
* Advanced toolbar to manage pipelines, modes, etc.
* Update region menu for in-place edits
* New inclusive and adaptive (dynamic) coloring schemes
* Zooming, rotating, etc. + minimap
* Presentation for hierarchical tags?
* Add editor themes (light/dark)

## Optimization
* Remove the SnapSVG library dependency (direct work with SVG with a simple wrapper)
* Downscale large images at edit phase

## Documentation & samples
* Update docs
* Add more samples for various use cases