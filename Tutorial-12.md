```Javascript
var Statestexp = React.createClass({  

         forceUpdateHandler(){
      this.forceUpdate();
         //viewleri tekrar render eder
         },
         
  render: function() {
   return (
       <div>
            <button onClick = {this.forceUpdateHandler}>FORCE UPDATE</button>
            <h4>Random number: {Math.random()}</h4>
         </div>
      );
  }
});

ReactDOM.render(
  <Statestexp />,
  document.getElementById('app')
);
```