<a name="ProviderState"></a>

## ProviderState
Represents the state management for the provider.
This class provides methods to interact with the state store.

**Kind**: global class  

* [ProviderState](#ProviderState)
    * [new ProviderState()](#new_ProviderState_new)
    * [.dispatch](#ProviderState+dispatch) ⇒ <code>function</code>
    * [.subscribe](#ProviderState+subscribe) ⇒ <code>function</code>
    * [.get()](#ProviderState+get) ⇒ <code>Object</code>
    * [.set(state)](#ProviderState+set)
    * [.setInitState()](#ProviderState+setInitState)
    * [.setCustomState(name, value)](#ProviderState+setCustomState)
    * [.setBulkCustomState(obj)](#ProviderState+setBulkCustomState)
    * [.deleteCustomState(name)](#ProviderState+deleteCustomState)
    * [.mergeCustomState(newState)](#ProviderState+mergeCustomState)
    * [.clear()](#ProviderState+clear)

<a name="new_ProviderState_new"></a>

### new ProviderState()
Constructs a new ProviderState instance.
Initializes the state store.

<a name="ProviderState+dispatch"></a>

### providerState.dispatch ⇒ <code>function</code>
Retrieves the dispatch function from the store.

**Kind**: instance property of [<code>ProviderState</code>](#ProviderState)  
**Returns**: <code>function</code> - The dispatch function.  
<a name="ProviderState+subscribe"></a>

### providerState.subscribe ⇒ <code>function</code>
Retrieves the subscribe function from the store.

**Kind**: instance property of [<code>ProviderState</code>](#ProviderState)  
**Returns**: <code>function</code> - The subscribe function.  
<a name="ProviderState+get"></a>

### providerState.get() ⇒ <code>Object</code>
Retrieves the current state from the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  
**Returns**: <code>Object</code> - The current state object.  
<a name="ProviderState+set"></a>

### providerState.set(state)
Sets the state in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>Object</code> | The new state to set. |

<a name="ProviderState+setInitState"></a>

### providerState.setInitState()
Sets the initial state in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  
<a name="ProviderState+setCustomState"></a>

### providerState.setCustomState(name, value)
Sets a custom state variable in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The name of the custom variable. |
| value | <code>\*</code> | The value to set for the custom variable. |

<a name="ProviderState+setBulkCustomState"></a>

### providerState.setBulkCustomState(obj)
Sets multiple custom state variables in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | An object containing key-value pairs of custom variable names and values. |

<a name="ProviderState+deleteCustomState"></a>

### providerState.deleteCustomState(name)
Deletes a custom state variable from the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The name of the custom variable to delete. |

<a name="ProviderState+mergeCustomState"></a>

### providerState.mergeCustomState(newState)
Merges new state into the custom state in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  

| Param | Type | Description |
| --- | --- | --- |
| newState | <code>Object</code> | The new state object to merge. |

<a name="ProviderState+clear"></a>

### providerState.clear()
Clears the state in the store.

**Kind**: instance method of [<code>ProviderState</code>](#ProviderState)  
