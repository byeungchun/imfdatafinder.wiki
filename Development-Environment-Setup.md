### 1. React setup

* Create initial React files on main folder

  ```
  npx create-react-app .
  ```

* Remove unnecessary default files
  > App.test.js, index.css, logo.svg, serviceWorker.js

* Modify App.js, index.js file

  index.js
  ```javascript
  import React from 'react';
  import ReactDOM from 'react-dom';
  import App from './App';

  ReactDOM.render(<App />, document.getElementById('root'));
  ```

  App.js
  ```
  import React from 'react';

  function App() {
    return (
      <div className="App">
        <h1>Hello IMF data finder</h1>
      </div>
    );
  }

  export default App;
  ```

### 2. Copy Bootstrap CSS link
