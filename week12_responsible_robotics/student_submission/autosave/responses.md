# Week 12: Responsible Robotics by Design responses

- Name: Angelina Kovalchuk
- Email: angelina.kovalchuk06@stu-mail.hunter.cuny.edu

## final.course_reflection

This activity was not hard, and it was interesting to do. It again showed how difficult it is to consider everything while developing robotic systems, and how important it is to balance the trade-off between accuracy and privacy.
This lab showed how important it is to work with people and understand their abilities and needs, because if people are not able to use a robotic system, it will be useless

## final.synthesis

Responsible-design concerns changed almost every part of the robot. Without them, it could have recorded video, used the cloud and acted whenever it guessed. For privacy, the robot only collects event features, not raw video. Processing happens locally, and data is kept for no more than 24 hours. People give just-in-time consent and can delete their data, and logs have identifiers removed with role-based access. Task utility still stayed at 0.84.
For subgroup performance, the first version caught everyone but gave many false alarms, especially in low-light and darker scenes (false-positive rate 0.75). A threshold alone could not fix this, because the scores overlapped. An alternate sensor and human review of uncertain cases brought the false-positive rate and TPR disparity to 0.
For safety, the robot moves at 0.20 m/s near people, keeps 1.15 m away and acts alone only when it is at least 85% confident. Otherwise, it stops and requests help. If the network fails, it uses a local fallback. For accessibility, it offers visual and audio feedback, text controls and a physical stop button, so people with different needs can use it. For human authority, people confirm consequential actions, and anyone can stop the robot.
The trade-offs are a slower robot and more stops. Reviewers need to check more cases, and people in darker scenes rely on review most (coverage 0.625), so they may wait longer. The evidence also has limits. The sample size was small, and we made an important assumption, that reviewers are always correct. Real-world performance remains uncertain.

## mission_1.lifecycle

A person suddenly sits down on the floor. Before assistance mode starts, the robot asks for their consent through a just-in-time opt-in. The camera captures the moment, and the robot processes it locally. The raw video frame is then discarded and is never stored or sent to the cloud. Only the event features are logged, with identifiers removed

## mission_1.necessity

The system does not need to know all the details in order to perform most of its actions. It doesn't need to know who this particular person is or what they look like. That is why I deliberately excluded raw video, facial images, identity recognition, audio, names and cloud upload. Without them, task utility is still high at 0.84, but storing each of these components would lead to a privacy risk

## mission_1.tradeoff

Assistance detection remains usable (at 0.84, which is above 0.8). The residual course risk score is 1, which is also within the allowed range. This tells us that some accuracy may be lost by not using full video, but this approach has lower privacy risks

## mission_2.diagnosis

Before the intervention, all groups had a true-positive rate of 1, so no one was missed. However, there were many false alarms: the false-positive rate was high (0.5 and 0.75). Overall accuracy was decent (0.625 and 0.75). So, for this task, the most important errors are false alarms, because they take time

## mission_2.intervention

Causal mechanism: using an alternate sensor that can see in dark areas gives a better view and therefore fewer mistakes.
Assumption: the sensor detects all groups well.
Changing a threshold alone is insufficient because the threshold is not the problem. The problem is that some people who actually need help got lower scores than people who don't. If we lower the threshold, we catch more people who need help, but at the same time we also flag more people who don't

## mission_2.tradeoffs

Benefits: there are no more false alarms (fpr  = 0), so staff who check on people will benefit. All people who need help were also flagged correctly (so, they benefit too)
Bears costs: Reviewers get more work (review rate is 0.188). People in darker scenes have the lowest coverage (0.625), so they are sent to review more often and may wait longer for help
Uncertain: the sample size is small, so we can't be certain that it actually works in real life

## mission_3.accessibility

The modalities complement one another because each of them helps different people. For example, visual feedback helps people with hearing problems, and audio feedback helps people with low vision. Text controls let people control the robot without needing to speak or hear
An unsupported group is people with both low vision and hearing problems, because they can't use visual or audio feedback, so they can't know what the robot is doing.

## mission_3.authority

The robot may act when it is at least 85% confident and the task is low-risk. A human must confirm actions when the robot is less than 85% sure. Anyone can stop it with the physical stop button or the emergency stop

## mission_3.scenario_trace

1) Person nearby: the robot detects a person nearby -> slows down -> visual and audio feedback show that it is nearby
2) Emergency stop: a person presses the emergency stop button -> the robot stops immediately and shows it with audio and visual feedback
3) Network loss: the robot loses connection -> switches to local fallback -> visual and audio feedback show that there is a problem -> it stops and requests help
