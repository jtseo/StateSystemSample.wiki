 VScriptEditor is editing tool for the StateSystem. Even the VScriptEditor is made by itself. The VScriptEditor in bellow figure is one of the StateMain(it will explain bellow). Of course all of functions to configure this editor are made by c++ and c# script of the unity.

https://github.com/jtseo/StateSystemSample/assets/7019168/0772b26e-0384-4693-905a-4cb2189e284e


![Untitled (1)](https://github.com/jtseo/StateSystemSample/assets/7019168/fc7e841d-10a6-4195-af19-2d3eab4c1aba)


Basic of components.

- StateMain
    - It’s kind of package. In above of figure, you can find other StateMain. like the MouseEventControl is support mouse interfacing system. it support ignore mouse drag too short move to guess a dragging. it will convert the event to a click.
- State
    - Most important components are the State and the Link. the State is literally expressing a state. In StateSystem, the States can exist simultaneously. the States can transit, append, call and return to other states. Also it can delete itself or run just functions without any changing of states.
- Link
    - The Link is connecting a state to other state. Also it include functions. Some of functions are check conditions and decide to run this link or not. And some of specific links(the dummy, the return and the release) are run a specific function for each type of links.
    - Type of Links
        - transit(changing)
            - it remove current state and create next state.
        - add
            - it append new state.
        - dummy
            - it run functions in current link. Actually all of links can get functions not only for dummy.
        - call
            - it suspend current state and call next state. It’s mean create a state. And when meet a return type, it will resume this current state.
        - return
            - it used with call. Without a call, this will not work.
        - release
            - it remove current state.
        - linkcopy
            - it’s copy all of links for the next state to current state.
