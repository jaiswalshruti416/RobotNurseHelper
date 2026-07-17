# RobotNurseHelper - TTS Stop/Interrupt Task

- [x] Locate and implement server-side logic to interrupt speech immediately on “stop/停止/停”

- [x] Update `RobotNurseHelper/Server/Kebbi/mainwindow.cpp` stop block to clear queued TTS commands before sending `stoptts=true`

- [ ] (Optional follow-up) If interruption is still delayed, adjust Whisper stop detection latency (VAD/speech end timing) to emit stop earlier
- [ ] (Follow-up) Confirm Kebbi robot-side implementation of `stoptts` by inspecting `Kebbi/RobotCommand.pb.*` or robot handler code

