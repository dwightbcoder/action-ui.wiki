# `class` Action

A Promise-backed event handler with before/after global events

When an action is triggered via `click` or `submit` the target element will have CSS classes applied based on the action state of `loading`, `success`, or `fail`

## Usage

```es6
let action = Action.create({name:'my-action', handler:(resolve, reject, data) => resolve(data)})
```

## Example: Basic Form

With the default configuration you can simply supply a `ui-action` attribute to a form.

When the form is submitted an Action with a new Request based on the form will be created and ran.

The request will be populated with the form data and sent using Fetch.

```html
<form action="/submit/form" method="post" ui-action="submit-form">
    <input name="name">
    <textarea name="comment"></textarea>
    <button>Submit</button>
</form>
```
You can respond to this Action by listening to the after event:

```es6
document.addEventListener('action.after', e =>
{
    alert('Action finished: ' e.detail.name)
    console.log('action.after', e.detail)
})
```
