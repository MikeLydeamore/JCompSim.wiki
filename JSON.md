For 'simple' models, it is possible to represent the state-transition system using two JSON files which can be directly inputted into the simulator without changing any code. Two JSON files are required: one representing the states and one representing the transitions.

## States
The states JSON lists each state of the model and it's initial value. An example:

    {
       "S": 90,
       "I": 10,
       "R": 0
    }

This defines 3 states: S, I and R with initial values 90, 10 and 0 respectively.

## Transitions
The transitions JSON is slightly more involved. There are currently two types of transition implemented in the JSON system: Individual and Mass-Action transitions. Both types of transitions require a `source_state`, a `destination_state`, and a `parameter`. For an Individual transition, the `transition_type: "individual"` must be specified. For a mass-action transition, the `transition_type: "mass-action"` must be specified. Mass action transitions can also have an array of `governing_states` that are used to determine the mass for the action. For the SIR model, the following transitions JSON is used:

    [
	{
		"source_state": "S",
		"destination_state": "I",
		"parameter": 0.0000159,
		"transition_type": "mass-action",
		"governing_states": ["I"]
	},
	{
		"source_state": "I",
		"destination_state": "G",
		"parameter": 0.0175,
		"transition_type": "individual"
	},
	{
		"source_state": "G",
		"destination_state": "I",
		"parameter": 0.0357,
		"transition_type": "individual"
	},
	{
		"source_state": "G",
		"destination_state": "S",
		"parameter": 0.0175,
		"transition_type": "individual"
	}
    ]

More examples are available inside the repository's `Models` directory.