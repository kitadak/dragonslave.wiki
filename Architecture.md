# Lessons from Game Engine Architecture

All the good things in a game engine without the ruthless maintainence.

![Ayee~~](http://i62.tinypic.com/xnrq87.jpg)

## Basic outline
 - System management
 - Event systems
 - Resource or "Asset" manager
 - Game loop vs. Event driven
 - Rendering engines
 - Scene graph
 - Scripting
 - Debugging/tracing, and profiling

## System management

### Initialization and destruction

There are many systems in a game, each with resources that need to be initialized and cleaned up. In the usual RAII C++ model, initialization is usually left in the constructor, and cleanup, in the destructor. Nonetheless, for a game engine, there are many systems that have to coordinate when they are constructed and destructed. This is not easily done with the usual constructor and destrustor without `new` or `delete`, C++ operators that we generally want to avoid in modern C++. As a result, a much simpler alternative is to create function calls that cause initialization and clean up.

In our case, we use the convention, `init` and `destroy`.

```
class Subsystem 
{
public:
    Subsystem();
    virtual ~Subsystem();

    void init() { // do construction here }
    void destroy() { // do destruction here }
};
```

That way, when we wanted to start up the program, we simply call the functions:

```
// Initialize all subsystems
input_subsystem.init();
graphics_subsystem.init();
audio_subsystem.init();
ai_subsystem.init();
...

// Destroy all subsystems
...
ai_subsystem.destroy();
audio_subsystem.destroy();
graphics_subsystem.destroy();
input_subsystem.destroy();
```

Take note that we destroy systems in the reverse order they were constructed. Dreadfully simple, easy to maintain, and solves the problems we want to.

## Avoiding the singleton pattern

Many nightmare-ish debugging stories have been had because of the singleton pattern. There are many problems with the singleton pattern, but the most blatant one is that it *tightly* couples itself with any entity that uses it. 

![Now kith~~](http://i.imgur.com/2Ian2YK.jpg?fb)

~~Gross!

To fix this problem, we opt in for "initializer" dependency injection. Remember the previous methods, `init` and `destroy` mentioned above. Well, we can simply pass along requisite subsystems into that constructor. Through this, we enable polymorphlism, encourage conscious dependencies, and simplify debugging.

```
window.init(queued_input_manager);
// Only inject what is necessary
graphics_manager.init(window);
// window.make_context_current()
// glewInit()
// ...
mesh_manager.init(graphics_manager);
// Polymorphism is allowed
cached_texture_manager.init(graphics_manager);
material_manager.init(graphics_manager, cached_texture_manager);
```

Because we destroy systems in the reverse order they were initialized, we guarantee that dependants will be destructed before their dependencies. We solve the dependency monster that is the singleton pattern in a single(ton) swoop.

## Delegation pattern or behavior injection

In certain scenarios, it seems like too much is handled by a single class. This can be seen in the `Window` class, which manages the state of the current window. Nonetheless, a lot of things feed into the window. Most notably, input. Input is specific to each window, but it seems like a separate concept that should be abstracted from the window. Additionally, there are different ways to handle input. For instance, in our case, we opted in for a queued input handler. In other games it might be better to use a state engine, as it is simpler to work with.

To solve this, we use the delegation pattern. Rather than having a single class handle everything that it owns, we delegate certain aspects to classes better suited for it. In the case of the window, we would program it as follows:

```
window.set_input_manager(queued_input_manager);
texture_manager.set_image_loader(image_loader);
```

While this is similar to dependency injection, but distinguish between the two in that while dependency injection allows two separate subsystems to intermingle, delegation allows a single subsystem to swap in and out interesting behaviors.