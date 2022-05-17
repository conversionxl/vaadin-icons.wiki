### SOP: Adding Icons

Vaadin iconset and font build process. They ship 600 icons, we only need some.

1. `conversionxl/vaadin-icons` fork has a custom `gulpfile.js`, clone, install deps.
2. vaadin-icons/gulpfile.js: modify `const cxlVaadinIconset`.
<img src="https://user-images.githubusercontent.com/1642796/168770769-1ebf2126-21f5-45f4-8006-4577ba132306.png" width="220">

3. vaadin-icons: run `npx gulp icons iconfont`.
<img src="https://user-images.githubusercontent.com/1642796/168777095-51cda50a-210d-4138-8b2f-cec703722053.png" width="50%">


4. iron-iconset-svg[name="vaadin"]: copy-paste vaadin-icons/iconset.html `<g>` elements to `conversionxl/aybolit/packages/cxl-lumo-styles/src/icons.js`.

<img src="https://user-images.githubusercontent.com/1642796/168775451-db8cb1d4-ca72-45ba-bd09-33c19454304e.png" width="60%">

5. iron-iconset-svg[name="vaadin"]: copy-paste vaadin-icons/vaadin-icons.woff2 base64 encoding to `conversionxl/aybolit/packages/cxl-lumo-styles/src/icons.js`.
##### Generate base64 hash for woff2 icon font using:
	- `$ base64 vaadin-icons.woff2 > vaadin-icons.txt`
		ref: https://stackoverflow.com/a/26872453/1232232
	OR
	- https://hellogreg.github.io/woff2base/
	
<img src="https://user-images.githubusercontent.com/1642796/168777572-104370b2-f666-42fe-bda5-675e44126f74.png" width="75%">

6. style#cxl-lumo-styles-vaadin-icons: add / change CSS custom properties, get unicode values from step #3 task output to `conversionxl/aybolit/packages/cxl-lumo-styles/src/icons.js`.
<img src="https://user-images.githubusercontent.com/1642796/168778221-d03e2512-f74a-4640-80e2-b975acd3440e.png" width="320">


