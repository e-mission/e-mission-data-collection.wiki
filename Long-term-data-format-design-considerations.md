# Long term data format design considerations

## Requirements:

1. Our basic model is an infinite length linked list where the nodes are
locations and the links are trips/sections. In order to make navigation of this
list easier, each node and edge will have front and back pointers.
2. We can retrieve any subsequence of this list by providing start and end
times, or by querying on the node and edge decorators.
3. The edges should support decorations. Some examples are:
  - Fuel consumption: When we integrate with the bluetooth OBD port reader, we
    will get a graph of fuel consumption wrt time, which can be a decoration
    for automobile trips
  - Road surface: When we integrate with the accelerometer, we can get a graph
    of pavement quality over time (ala biketastic)
  - Temperature: We can integrate with the temperature sensor to get a graph of
    ambient temperature over time - was that bus/train overheated or overcooled
    or comfortable?
  - Mood: We can integrate with mood prompts to provide an indication of travel
    quality over time...

## Big question: 

Should the segmentation into various modes be part of the original structure or should it be a decoration?

1. Argument for structure: The notion of a trip consisting of a set of segments
seems pretty natural. Each of those decorations can apply to a section in
addition to a trip.
1. Argument for decoration: Trips sections are only really useful for
multi-modal trips. We want to have a lot more multi-modal trips, and we think
that there will be a lot more multi-modal trips, but are they so fundamental
that they should go into the main structure?
