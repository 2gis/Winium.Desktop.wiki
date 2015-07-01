### Table of Contents ###
- [app](#app)
- [launchDelay](#launchdelay)
- [debugConnectToRunningApp](#debugconnecttorunningapp)
- [keyboardSimulator](#keyboardsimulator)

#### app ####
The absolute local path to an `.exe` file to be started. Note that this capability is not required if `debugConnectToRunningApp` is specified.

e.g., `C:\test\app.exe`

***

#### launchDelay ####
Launch delay in milliseconds, to be waited to let visuals to initialize after application started.

e.g., `0` (default)

***

#### debugConnectToRunningApp ####
If `true`, then application starting step are skipped.

e.g., `true` or `false` (default)

***

#### keyboardSimulator ####
Keyboard simulator type.

e.g., `BasedOnWindowsFormsSendKeysClass` or `BasedOnInputSimulatorLib` (default)