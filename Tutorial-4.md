```Javascript
var JsExpressions = React.createClass({
  render: function() {
  var i = 1;

      return (
         <div>
            <h1>{i == 1 ? 'True!' : 'False'}</h1>
         </div>
      );
  }
});

ReactDOM.render(
  <JsExpressions />,
  document.getElementById('app')
);
```