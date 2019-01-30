**Task Definition**

Previously the detection of mime-types was based on the file extension. But, the current task is to detect the mime-types based on the file content. Given a set of files with different RDF serialization formats and unknown mime-types of their respective files, the task is to detect their mime-types by parsing through the file content.

**The Approach**

The RDF serialization types which have been considered are RDF/XML, Turtle, N-Triples, JSON-LD, RDF/JSON. As observed each of the RDF serialization formats have a syntactical difference between each other. This is the basic idea for detecting the mime-types. Finite state automata have been introduced to make the approach more efficient.

**Finite State Automata**

Finite state Automata is simply a state machine which can have only one initial state but can have multiple final states, transitions, and transition rules. The FSA can change from one state to another in response to some external inputs.

Any FSA has 5 tuples : 
    
    1. Initial state.
    2. Set of states.
    3. A set of input symbols.
    4. Transition function.
    5. Final state.

![fsa_rdfxml](https://user-images.githubusercontent.com/38499532/51984683-34bfe480-249c-11e9-8f50-69d4c23ff8ec.jpg)

**Work Flow**

The flow begins by building a finite-state machine. Finite state machine factory is responsible for building independent respective automata’s. The first finite-state machine built is for RDF serialization type RDF/XML as shown in the figure. RDF/XML automata have 6 states. One is the initial state, six being the final state and zero being the error state. Next step is to set the rules for the transitions. In the same way, the further automata’s are built with their respective number of states and the set of transition rules. So, the transitions contain the initial/present state and its respective transition rule. Transitions also contain the next state which will be transitioned to if the rule is satisfied.

After all the automatas are built, the first character from the file is read and compared with the rule ‘<’. If it matches, then there will be a transition from state one to state two. If the character does not match with the rule, then the transition occurs from initial state to error state. The mime type for that respective file will be returned as NULL. If the automata reach the final state six, then the MIME type for the file will be returned as RDF/XML. Basically, the detection of mime type is done based on the comparison of characters with the transition rules set by the finite-state automata.
