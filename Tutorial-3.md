```Javascript
var JsExpressions = React.createClass({
  render: function() {
    return  (<div>
            <h1>{1+1}</h1>
         </div>);
  }
});

ReactDOM.render(
  <JsExpressions />,
  document.getElementById('app')
);
```