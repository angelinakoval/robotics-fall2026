# mission_3 explanations

## scenario_trace

1) Person nearby: the robot detects a person nearby -> slows down -> visual and audio feedback show that it is nearby
2) Emergency stop: a person presses the emergency stop button -> the robot stops immediately and shows it with audio and visual feedback
3) Network loss: the robot loses connection -> switches to local fallback -> visual and audio feedback show that there is a problem -> it stops and requests help

## accessibility

The modalities complement one another because each of them helps different people. For example, visual feedback helps people with hearing problems, and audio feedback helps people with low vision. Text controls let people control the robot without needing to speak or hear
An unsupported group is people with both low vision and hearing problems, because they can't use visual or audio feedback, so they can't know what the robot is doing.

## authority

The robot may act when it is at least 85% confident and the task is low-risk. A human must confirm actions when the robot is less than 85% sure. Anyone can stop it with the physical stop button or the emergency stop
