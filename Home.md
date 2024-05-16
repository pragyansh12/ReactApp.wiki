Welcome to the ReactApp wiki! - Pragyansh

React lifecycle methods are special methods in class components that allow you to run code at specific points in the lifecycle of a component. These methods can be categorized into three phases:

1. **Mounting**: When the component is being created and inserted into the DOM.
2. **Updating**: When the component is being re-rendered as a result of changes to props or state.
3. **Unmounting**: When the component is being removed from the DOM.

Here is a detailed explanation of each phase and the lifecycle methods associated with it:

### Mounting Phase
This phase covers the initial creation and insertion of the component into the DOM. The methods involved are:

1. **`constructor(props)`**:
   - Called when the component is instantiated.
   - Used for initializing state and binding event handlers.
   - Example:
     ```javascript
     constructor(props) {
         super(props);
         this.state = { count: 0 };
         this.handleClick = this.handleClick.bind(this);
     }
     ```

2. **`static getDerivedStateFromProps(props, state)`**:
   - Invoked right before rendering when new props or state are being received.
   - Should return an object to update the state or `null` to update nothing.
   - Example:
     ```javascript
     static getDerivedStateFromProps(props, state) {
         if (props.value !== state.value) {
             return { value: props.value };
         }
         return null;
     }
     ```

3. **`render()`**:
   - The only required method in a class component.
   - Returns the JSX that defines the component's UI.
   - Example:
     ```javascript
     render() {
         return <div>{this.state.count}</div>;
     }
     ```

4. **`componentDidMount()`**:
   - Called after the component is mounted and inserted into the DOM.
   - Suitable for initializing things like network requests or subscriptions.
   - Example:
     ```javascript
     componentDidMount() {
         this.interval = setInterval(() => this.setState({ count: this.state.count + 1 }), 1000);
     }
     ```

### Updating Phase
This phase occurs when the component is being re-rendered due to changes in props or state. The methods involved are:

1. **`static getDerivedStateFromProps(props, state)`**:
   - Same as in the mounting phase, called before every re-render.

2. **`shouldComponentUpdate(nextProps, nextState)`**:
   - Called to determine whether the component should re-render.
   - Returns `true` (default) to re-render or `false` to prevent re-render.
   - Useful for performance optimization.
   - Example:
     ```javascript
     shouldComponentUpdate(nextProps, nextState) {
         return nextState.count !== this.state.count;
     }
     ```

3. **`render()`**:
   - Same as in the mounting phase, renders the component's UI.

4. **`getSnapshotBeforeUpdate(prevProps, prevState)`**:
   - Called right before the most recently rendered output is committed to the DOM.
   - Returns a value that is passed to `componentDidUpdate`.
   - Used to capture information (e.g., scroll position) before the DOM updates.
   - Example:
     ```javascript
     getSnapshotBeforeUpdate(prevProps, prevState) {
         if (prevProps.list.length < this.props.list.length) {
             return this.listRef.scrollHeight;
         }
         return null;
     }
     ```

5. **`componentDidUpdate(prevProps, prevState, snapshot)`**:
   - Called after the component's updates are flushed to the DOM.
   - Suitable for making network requests based on updated props or state.
   - Example:
     ```javascript
     componentDidUpdate(prevProps, prevState, snapshot) {
         if (snapshot !== null) {
             this.listRef.scrollTop = this.listRef.scrollHeight - snapshot;
         }
     }
     ```

### Unmounting Phase
This phase occurs when the component is being removed from the DOM. The method involved is:

1. **`componentWillUnmount()`**:
   - Called right before the component is unmounted and destroyed.
   - Suitable for cleaning up things like network requests, subscriptions, or timers.
   - Example:
     ```javascript
     componentWillUnmount() {
         clearInterval(this.interval);
     }
     ```

### Error Handling
In addition to the phases above, there are lifecycle methods for error handling:

1. **`static getDerivedStateFromError(error)`**:
   - Called when an error is thrown in a descendant component.
   - Used to update the state to display an error boundary UI.
   - Example:
     ```javascript
     static getDerivedStateFromError(error) {
         return { hasError: true };
     }
     ```

2. **`componentDidCatch(error, info)`**:
   - Called after an error has been thrown in a descendant component.
   - Used to log error information.
   - Example:
     ```javascript
     componentDidCatch(error, info) {
         logErrorToService(error, info);
     }
     ```

These lifecycle methods provide a robust way to manage component state and behavior throughout the life of a React component, ensuring that the UI is responsive, efficient, and predictable.