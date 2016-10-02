```Javascript
var Stateexp = React.createClass({  
getInitialState: function() {
 return {
   header: 'Header from state...',
         content: 'Content from state...'
         };
         },
  render: function() {
  

   return (
        <div>
            <h1>{this.state.header}</h1>
            <h2>{this.state.content}</h2>
         </div>
      );
  }
});

ReactDOM.render(
  <Stateexp />,
  document.getElementById('app')
);
```