On-screen indicators point out the location of patients and hospitals.

The indicator is instantiated in the LevelScene as *_indicator*

**Adding an indicator**
`        
AMBHospital *hospital = [[AMBHospital alloc] init];
...
[_indicator addTarget:hospital];
`
