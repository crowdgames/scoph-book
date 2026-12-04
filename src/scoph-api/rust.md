# Scoph as a Rust Crate

Scoph is written in the Rust programming language. Thus it can be used as a regular crate dependency in your project.
You can add scoph to your project with

<!-- TODO: Scoph is not available on crates.io yet -->
```
$ cargo add scoph
```

## Scoph Types

To begin, import scoph prelude into your project
```rs
use scoph::prelude::*;
```

This will give you the basic scoph types, `BehaviorTree` and `Interpreter`. An `Interpreter` object is what actually runs a TRRBT program but must be constructed with a
`BehaviorTree`. A `BehaviorTree` is a read-only structure that lets you look into the nodes of the tree, which an interpreter will run the program based off of. Below is
a typical code recipe for constructing an interpreter.
```rs
// somewhere in the init code of your program

// Option 1: load the BehaviorTree from a file on your system
let bt = BehaviorTree::load_from_json("path/to/game.json")
    .expect("This file should exist on your system relative to your programs current working directory");

let mut intrp = Interpreter::new(bt);

// Option 2: load the BehaviorTree from inline text
const GAME: &str = r#"
{
    "name":"",
    "desc":"",
    "tree":{
        "type":"order",
        "comment":"",
        "nid":"",
        "children":[{
            "type":"set-board",
            "comment":"",
            "nid":"",
            "pattern":{"main":[["_","_","_"],["_","_","_"],["_","_","_"]]}
        }]
    }
}"#;

let bt2 = BehaviorTree::load_from_json_text(GAME)
    .expect("Errors can also occur if JSON is invalid");

let mut intrp2 = Interpreter::new(bt2);
```

## Running Your Program

In your own, you're going to need a way to view the board and status of the interpreter as it updates. In Scoph this is done with the visitor pattern by implementing
the trait `scoph::interpeter::Visitor`. The trait looks like this:
```rs
/// Allows users to view into an interpreter's current state as it runs
pub trait Visitor {
    /// Provides the name and description of the tree to be displayed however deemed fit.
    fn startup(&mut self, tree_name: &CStr, tree_description: &CStr);

    /// Provides a look into the current state of the tile map.
    fn view_board(&mut self, board: &TRRBTPattern);

    /// Prints out the current call stack. By default prints to stdout.
    fn stack_trace(
        &mut self,
        call_stack: &[Frame],
        transform_stack: &[Transform],
        passed_frames: &[Frame],
    );

    /// Presents the available rewrite choices to the player when the interpreter pushes a player
    /// node
    fn present_choices(&mut self, player_id: &PlayerId, choices: &PlayerChoices);
}
```

Each method has a default implementation that prints to stdout. The only ones that are required for your game to work are `startup` and `present_choices`. 
However it's reccomended you implement `view_board` so that you can view the contents of the board at the current interpreter tick.

Usually, you'll create your own visitor object and implement the methods to fit your needs. Scoph does provide some defaults like `Printer` that will print to stdout, and `Dummy`
which will do nothing.

The lifecycle of a Scoph interpreter is as follows
- load your BehaviorTree and construct your Interpreter
- Initialize the `Interpreter` by having it call startup on your visitor
- Have the `Interpreter` run until:
    - it encounters a `player-choice` node and calls `present_choice` on your visitor
        - Have the player make their choice and continue running
    - the program ends in an outcome

An example of this would look like
```rs
use scoph::prelude::*;
use scoph::interpreter::{
    Visitor,
    visitor::Full,
    // An enum describing an error an Interpreter would encounter
    IError
};

struct MyVisitor {
    /// TRRBTPatterns are the rust representation of the data type. 
    /// You can look at the API docs for their methods and ways to view their strings.
    /// In our example we'll just be saving states.
    board_states: Vec<TRRBTPattern>,
}

impl Visitor for MyVisitor {
    fn startup(&mut self, tree_name: &CStr, tree_description: &CStr) {
        /// Call any initialization code here. In this example we'll just print.
        println!("Game Name: {}", tree_name);
        println!("Game Description: {}", tree_description);
    }

    fn view_board(&mut self, board: &TRRBTPattern) {
        self.board_states.push(board.clone());
    }

    fn present_choices(&mut self, player_id: &PlayerId, choices: &PlayerChoices) {
        // player choices are an indexable list of tuples. 
        for i in 0..choices.len() {
            let (
                // these are the patterns of the rewrite under this player node in the transformed tree
                // they will always be in the same order as they are in the tree
                (lhs, rhs),
                
                // this is a slice full of (usize, usize) tuples that represent 
                // the coordinates of the top-left matches of the left-hand pattern.
                matches
            ) = choices.get_index(i).unwrap();
        }
    }
}

fn main() -> Result<(), IError> {
    /// We'll assume this is a game that has a player-choice node
    let bt = BehaviorTree::load_from_json("path/to/game.json")?;
    let mut intrp = Interpreter::new(bt);

    let mut mv = MyVisitor { board_states: vec![] };
    
    // this is a convenience method that will automatically call startup and continue running the program
    intrp.run::<Full>(&mut mv)?;
    
    // after viewing the available choices, the interpreter can be told the player's decision by providing 
    // the index of of the rewrite node and the index of the chosen match coordinate.
    intrp.player_choose(0, 0);
    while intrp.outcome().is_none() {
        intrp.resume::<Full>(&mut mv)?;
        intrp.player_choose(0, 0);
    }

    // once the game ends our game will have an outcome, which we represent with an enum
    if let Some(outcome) = intrp.outcome() {
        match outcome {
            Outcome::Tie => {},
            Outcome::Win(pid) => {},
            Outcome::Lose(pid) => {}
        }
    }
}
```

You'll notice that when we call `Interpreter::run` and `Interpreter::resume`, we're passing in a type parameter with the struct `Full`. This is a "capability". 
A capability is a struct that implements the `Capabilities` trait:
```rs
// tells the interpreter what the visitor is allowed to do
trait Capabilities {
    fn can_view_board() -> bool {
        false
    }
    fn can_stack_trace() -> bool {
        false
    }
}
```

This saves a little bit on processing and moment-to-moment runs of your interpreter. In `scoph::interpreter::visitor`, you have a variety of capabilities to run your game.
`Full` just allows both, which most of the time you'll use.
