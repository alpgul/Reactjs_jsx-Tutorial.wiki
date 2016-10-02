```Javascript
var header= 'Header from state...',
         content= 'Content from state...';
var Propexp = React.createClass({  

  render: function() {
  

   return (
        <div>
            <h1>{this.props.headerProp}</h1>
            <h2>{this.props.contentProp}</h2>
         </div>
      );
  }
});

ReactDOM.render(
  <Propexp headerProp={header} contentProp={content} />,
  document.getElementById('app')
);
```