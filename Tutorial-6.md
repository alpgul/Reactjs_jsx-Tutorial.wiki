```Javascript
var Stateless = React.createClass({
  render: function() {
   return (
         <div>
            <Header/>
            <Content/>
         </div>
      );
  }
});
var Header = React.createClass({
  render: function() {
   return (
           <div>
            <h1>Header</h1>
         </div>
      );
  }
});
var Content = React.createClass({
  render: function() {
   return (
           <div>
            <h2>Content</h2>
            <p>The content text!!!</p>
         </div>
      );
  }
});

ReactDOM.render(
  <Stateless />,
  document.getElementById('app')
);
```