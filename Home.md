SPVM::Eg wiki.

# Class Names

JavaScript interface names are mapped to SPVM hierarchical class names.

For example, `HTMLElement` in JavaScript is `Node::Element::HTML` in SPVM.

# Method Naming Convention

SPVM method naming convesion is lower case + `_` such as `create_element`, but the method naming convesion of JavaScript library and DOM is camel case such as `createElement`.

SPVM::Eg method names follow SPVM method name conventions, although they do not conform to JavaScript library method names or DOM interface method definitions, 

```
class Eg::Node::Document {
  method create_element : Eg::Element ($tag_name : string) {

  }
}
```

