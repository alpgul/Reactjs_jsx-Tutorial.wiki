```Javascript
var Statepropexp = React.createClass({  
getInitialState: function() {
 return {
   header: 'Header from state...',
         content: 'Content from state...'
         };
         },
  render: function() {
  

   return (
        <div>
              <Header headerProp = {this.state.header}/>
            <Content contentProp = {this.state.content}/>
         </div>
      );
  }
});
var Header = React.createClass({ 
render: function() {
   return (
         <div>
            <h1>{this.props.headerProp}</h1>
         </div>
      );
  }
});
var Content = React.createClass({ 
render: function() {
   return (
         <div>
            <h2>{this.props.contentProp}</h2>
         </div>
      );
  }
});
ReactDOM.render(
  <Statepropexp />,
  document.getElementById('app')
);
```