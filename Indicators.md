On-screen indicators point out the location of patients and hospitals.

The indicator is instantiated in the LevelScene as *_indicator*

**Adding an indicator**

Add a sprite as a target. The Indicator class keeps track of all the targets and updates the positions on-screen every frame. If a target is on screen, the indicator is hidden, which prevents SpriteKit from rendering it.
        
    AMBHospital *hospital = [[AMBHospital alloc] init];

    ...

    [_indicator addTarget:hospital];


** Removing an indicator**

`
[_indicator removeTarget:hospital];
`