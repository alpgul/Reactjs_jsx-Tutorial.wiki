```Javascript
var Jsxcss = React.createClass({
  render: function() {
var myStyle = {
         fontSize: 100,
         color: '#FF0000'
      }

      return (
         <div>
            <h1 style = {myStyle}>Header</h1>
         </div>
      );
  }
});

ReactDOM.render(
  <Jsxcss />,
  document.getElementById('app')
);
```