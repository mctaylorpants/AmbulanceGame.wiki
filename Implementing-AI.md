# FiniteStateMachine
Implements an extremely basic finite state machine. This class provides the mechanism to change and set states, and run a custom method for every update loop depending on the current state. You can implement it by instantiating an instance of FiniteStateMachine, setting the controller to the class where the state functions are defined, setting an initial state, and calling update.

## Implementation
    #import "FiniteStateMachine.h"
 
    ...

        FiniteStateMachine *fsm = [[FiniteStateMachine alloc]init];
        fsm.controller = self;
        [fsm setState:@selector(testFunc)];
        [fsm update]; // should run this object's testFunc

    - (void)testFunc {
        NSLog(@"testFunc in AMBTrafficVehicle");
    }
