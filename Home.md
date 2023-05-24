Welcome to the shoggoth wiki!

Here is a brief example of shoggoth use:

1. Import the shoggoth base classes to your project, your environment variables and create a new Shoggoth instance.
In this example we use the custom class GPT3_5:

``` const Shoggoth = require('shoggoth');
const Mask = require('shoggoth/Masks/Mask.js');
const Convo = require('shoggoth/Convos/Convo.js');
const Model = require('shoggoth/Models/GPT3_5.js');
require('dotenv').config();

const shoggoth = new Shoggoth(); 
```

2. Create a mask from the base class and use it's base convo to create a new convo. 
You can also extend the base class to make more customizable Masks:

```
const greeter = new Mask(
    1,
    "You are a Greeter",
    "Greet the user.",
    "You should only answer in JSON format, with the following keys: thoughts, tool, and tool_input."
);

let greeter_base = []

greeter_base.push(greeter.system_prompt);
for (let i in greeter.examples_prompt) {
    greeter_base.push(greeter.examples_prompt[i]);
}
const convo = new Convo(greeter_base);
convo.max_input_tokens = 2000;
```
3. Get user input by adding messages to the convo:
```
const message = {"role": "user", "content": "Can you say hello world?"}
convo.addMessage(message); 
```

4. Create a new model object and update it's api key using dotenv. 
Since we are using the custom GPT3_5 model we don't need to pass parameters to the constructor:

```
const model = new Model();
model.apiKey = process.env.OPENAI_API_KEY;
```

5. Run the adjustConvo method. It will keep the mask system message and add messages from the chat until it reaches the maximum token limit:
```
convo.adjustConvo(model.tokenizer);
```
 
6. Send the convo to the shoggoth with the mask and the model objects. It will iterate until the mask uses the "send_message" tool:
```
async function chat() {
    return await shoggoth.sendConvo(greeter, convo, model); 
}
```