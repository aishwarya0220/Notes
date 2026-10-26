# Reconciliation

is the process react uses to figure out what changed b/w two renders and determine minimum necessary updates to the dom; when component's state changes, react cr8s a virtual dom tree(lightweight JS object copy of real dom; fast to cr8) for that component and its childrens; this virtual dom is compared with previous virtual dom tree; the updates are decided by a diffing algo which works on 2 rules: if diff element types(eg. change from div to span/section), react builds a new component tree and replaces old with new; if element types remain same(div remains div and its className or text content changes) then react keeps the dom node and only updates the specific attributes and its parent renders again

- diffing algo issues with lists: it compares elements in lists by their positions; if a new element added to 0th idx of list and remaining elements remain in same order, it may update each dom node to 1 below its prev and thus cr8 new node for the previously last element, thus inefficient algo. this is worse if list contains imp state; thus we use 
- keys
    <ul>
    {users.map(user => (
        <li key={user.id}>
        {user.name}
        </li>
    ))}
    </ul>

keys help in identifying new items/updates and make sensible reconciliation dcsns; however must avoid using indexes as keys. if an element is removed, keys shift relative to data. eg if 0: Alice 1: Bob, then on removing alice, bob gets 0th key thus stable keys are preferred like a,b,some value

- react.memo() - higher-order component (HOC) used to optimize performance by preventing unnecessary re-renders of a functional component when its parent re-renders(by default when parent component updates, all its children re-render automatically); works by wrapping child. re-renders only if its props change

# Controlled and uncontrolled components

1) Controlled component - form element whose value is ctrld by react state using props(such as value(<input value={name}>)) and event handlers(such as onChange) thus relying on react as its source of truth; adv include instant validatn of user i/p, conditional UI(disable submit btn), consistent data flow(thus ui in sync with app data)

2) Uncontrolled component - form element handled entirely by dom; instead of event handlers, we pull data directly from dom using useRef hook thus relying on DOM as its source of truth; typing into unctrld component doesnt automatically update react state rather react can set its initial value and read their current values when needed; can configure components as controlled or uncontrolled; uncontrolled are preferred bcoz less boilerplate(ctrld need useState -> bind a value prop -> attach onChange handler), avoid unnecessary re-renders or state overheads for simple interactions

    function handleSubmit() {
        alert("Name: " + nameRef.current.value);        // .current.value reads latest value when form is submitted
    }

    return (
        <div>
        <input ref={nameRef} placeholder="Enter your name" />
        <button onClick={handleSubmit}>