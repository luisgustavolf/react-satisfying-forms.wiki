# Hi!

Welcome to the lib docs. 

Feel free to make any suggestion and observation. And remember the lib's philosophy :

> _Wrap faster, use quickly ever after._

With this lib, you will able to build a full fledged form, with labels, validations, inspects, outside controls using **YOUR NATIVE COMPONENTS**, without messing with their props, like so:

```jsx
<Form onSubmit={yourSubmitHandler} inspect>
    <InputField fLabel={'longitude'} fName={'longitude'} fRequired/>
    <InputField fLabel={'latitude'} fName={'latitude'} fRequired/>
    <Form.Submit>
        {(submit) => { <button onClick={submit}/>}}
    </Form.Submit>
</Form>
```

Pretty nice, isn't it?

## Where should i start?
### The fast way
* [[Field's Anatomy]]
* [[Make your own FieldFactory]]
* [[Basic usage]]
* [[Validations]]

### The long way