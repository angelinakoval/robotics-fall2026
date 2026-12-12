# mission_1 explanations

## necessity

The system does not need to know all the details in order to perform most of its actions. It doesn't need to know who this particular person is or what they look like. That is why I deliberately excluded raw video, facial images, identity recognition, audio, names and cloud upload. Without them, task utility is still high at 0.84, but storing each of these components would lead to a privacy risk

## lifecycle

A person suddenly sits down on the floor. Before assistance mode starts, the robot asks for their consent through a just-in-time opt-in. The camera captures the moment, and the robot processes it locally. The raw video frame is then discarded and is never stored or sent to the cloud. Only the event features are logged, with identifiers removed

## tradeoff

Assistance detection remains usable (at 0.84, which is above 0.8). The residual course risk score is 1, which is also within the allowed range. This tells us that some accuracy may be lost by not using full video, but this approach has lower privacy risks
