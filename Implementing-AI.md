# FiniteStateMachine
Implements an extremely basic finite state machine. Meant to be subclassed so that each state becomes its own function. For instance, to create the TrafficeVehicle AI:

AMBTrafficVehicleAI.m:



    @implementation AMBTrafficVehicleAI

    - (void)testFunc {
        NSLog(@"RUnning state testFunc...");
    }
    @end


AMBTrafficVehicle.m:

    #import "AMBTrafficVehicleAI.h"

    ...

        FiniteStateMachine *fsm = [[AMBTrafficVehicleAI alloc]init];
        [fsm setState:@selector(testFunc)]; // sets the current state
        [fsm update]; // will run AMBTrafficVehicleAI's testFunc method

