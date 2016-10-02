```Javascript
var Attributes = React.createClass({
  render: function() {
    return <p data-myattribute = "somevalue">This is the content!!!</p>
  }
});

ReactDOM.render(
  <Attributes />,
  document.getElementById('app')
);
```