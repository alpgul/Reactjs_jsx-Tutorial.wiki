```Javascript
var Statestexp = React.createClass({  
getInitialState: function() {
 return {
   header: 'Header from state...'
         };
         },
         setstatehandler(){
         this.setState({header: 'Set state...'});
         
         },
         
  render: function() {
   return (
        <div>
            <h1>{this.state.header}</h1>
            <button onClick = {this.setstatehandler}>SET STATE</button>
         </div>
      );
  }
});

ReactDOM.render(
  <Statestexp />,
  document.getElementById('app')
);
```