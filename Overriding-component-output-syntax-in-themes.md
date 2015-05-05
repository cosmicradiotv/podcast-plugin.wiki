Component's output can be overridden in the theme by creating a partial in `{componentName}/{template}.htm`, where 

* `{componentName}` is the component name **or** [the alias used in page/layout](https://octobercms.com/docs/cms/components#aliases) 
* `{template}` is the partial to be replaced (see component documentation pages to see available partials).

This allows you to easily define per component/page based output (eg. main list with images, and then sidebar of best episodes without images)