# OpenGL: Not just for Neckbeards

OpenGL is an API to draw stuff on your computer. It provides a very low-level abstraction above your graphical hardware to allow the creation of performant programs without diving all the way down to the details of every driver. 

Learning OpenGL will make you...
 - Cooler
 - More attractive
 - Delusional
 - Smarter

## Where to start

It is very important to know where to being learning OpenGL. There are many books out there, but not all of them are created equal. The main reason is because many older books write about a version of OpenGL < 3.3 which has relics of the fixed pipeline, a terrible, terrible API that forced you to use abstractions such as Light, Materials, and Phong Shading as defined by them! YUCK!

So, do not pick up the Red OpenGL Bible. The new, blue [OpenGL Super Bible](https://www.google.com/search?q=SuperBibble+opengl&ie=utf-8&oe=utf-8#q=OpenGL+Super+Bible+7th+edition+filetype:pdf) is a pretty exhaustive overview of all the API has to offer. Nonetheless, while I still refer to it from time to time, I do not think it is the best way to learn OpenGL. Instead I would recommend opting in for more interactive tutorial: [Jason L. McKesson's Modern Graphics Programming](http://alfonse.bitbucket.org/oldtut/index.html)

That being said, this rest of the document is a quick and dirty overview of some basic graphics concepts

## Setting up a GL context

A GL context stores all the state associated with OpenGL. Usually, it is most closely associated with the visible window that the programmer wishes to draw on; this is not always the case, as OpenGL can be renderered offscreen. Nonetheless, order to do anything in OpenGL, one must first create a GL context to act on. In order to do this, we use a library called GLFW to create our windows and GLEW to access OpenGL extensions.

Take note the GLEW is included before GLFW. Here's the quick and dirty code:

```cpp
#include <iostream>
#include <cstring>
#include <GL/glew.h>
#include <GLFW/glfw3.h>

int window_width = 800;
int window_height = 600;
const char* window_title = "Quick and Dirty";
GLFWwindow* window = nullptr;

int main(int argc, char** argv)
{
    if (!glfwInit()) {
        std::cerr << "Failed to initialize GLFW" << std::endl;
        return -1;
    }
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_DOUBLEBUFFER, 1);
    window = glfwCreateWindow(window_width, window_height, window_title, nullptr, nullptr); 
    if (!window) {
        std::cerr << "Failed to create window" << std::endl;
        glfwTerminate();
        return -1;
    }
    glfwMakeContextCurrent(window);
    glewExperimental = 1;
    if (glewInit() != GLEW_OK) {
        std::cerr << "Failed to initialize GLEW" << std::endl;
        glfwTerminate();
        return -1;
    }
    // GL setup code
    while (!glfwWindowShouldClose(window)) {
        glfwPollEvents();
        // Interesting graphics
        glfwSwapBuffers(window);
    }
    glfwTerminate();
    return 0;
}
```
We use `g++ main.cpp -lGL -lGLEW -lglfw -o main` to compile this baby.

Okay, so what just happened? Well, we first initialize our window handling system, GLFW. After that, we configured the GL context we wanted to create. In this case, we are using an OpenGL 3.3 context with core profile. This means we're working with modern OpenGL, baby! Then we initialize our extension wrangler, GLEW. The `glewExperimental` flag has to be set for some operating systems to compile. Finally, we return, closing all windows. After that, we look until the window closed. This prevents the program from immediately terminating, so we can actually see the fruits of our labor.

Cool, let's now take a quick look at the graphics pipeline before we start any real graphics code.

## Some quick linear algebra

All transformations in graphics are done through the linear algebra structure, matrices. Essentially, with every transformation, we take the current basis and transform it into a new basis. Nonetheless, because matrix multiplication is strictly linear, working with 3 dimensional matrices would mean we would be restricted to linear operations, such as scale, shear, and rotate. In order to do operations such as translations, we lift the vectors to a higher dimension, where linear operations allow for translations. That is why vectors usually have 4 dimensions in graphical programming: x, y, z, as well as an additional dimension, w, which represents how much the vector is affected by translation. This allows us to distinguish between a directional vector (with w equal to 0) and a positional vector (with w equal to 1). While positional vectors are affected by translational transformations, directional vectors are not.

Anyways, to general method to apply transformations is just like that of changing a basis. Given a linear transformation, W, and vector x, the transformed vector x in basis W is simply Wx. Note this is a point of confusion for people starting out. This means that transformations are applied from right to left. 

A good way to think about linear transformations is to see the new basis as where the original basis would be after the transformation. Try applying that reasoning to these actual transformations.

### Scaling
```
sx   0   0   0
 0  sy   0   0
 0   0  sz   0
 0   0   0   1
```

### Rotation (Z)
Where `ca = cos(alpha)` and `sa = sin(alpha)`
```
 ca -sa  0   0
 sa  ca  0   0
 0   0  sz   0
 0   0   0   1
```

### Shearing
```
 1   s   0   0
 0   1   0   0
 0   0   1   0
 0   0   0   1
```

### Translation

This one is tricky to interpret. Nonetheless, we are basically doing a shear with respect to the lifted w axis.
```
 1   0   0   x
 0   1   0   y
 0   0   1   z
 0   0   0   1
```

And that's it! Those are the primary matrix transformations you need to be dangerous. Note that matrix operations can be chained together, i.e. given a rotation R,  shearing H, scaling S, and translation T, they can be applied to vertex x as TRHSx. This means we do the shearing first, then scaling, then the rotation, and finally the transformation. For most graphical problems, this general ordering is probably ideal. Nonetheless, the reasoning behind the ordering is that scaling and shearing are done in relative to the original model, not the rotated model, rotation is done with respect to the original of the original model, not that of the translated model.

## The Right Hand Rule

OpenGL coodinate system follows something called the right hand rule. To understand this rule, hold out your hand in front of you. Point your thumb up, then rotate your hand to point at yourself. Now, move your middle finger so that it is point towards the right. Your hand should form a set of axes. The thumb is the Y-axis; the pointer finger is the Z-axis; the middle finger is the X-axis. Furthermore, your fingers are pointing in the positive direction of all these axes.

## Understanding the graphics pipeline

In the past, the fixed pipeline made many assumptions; most of those assumptions were pretty spot on, so we recycle a lot of the concepts from the fixed pipeline.

Firstly, there is a concept of vertices. In 3D modeling, all models are composed of many, many vertices. These vertices are associated with one another to form shapes such as dots, lines and triangles. The first step of the pipeline is the send over a bunch of vertices.

Note that while sending these vertices, we describe what the stream of vertices represents; in many cases, every 3 represents a triangle. These vertices are in something known as __Model space__. This means that their locations are relative to the center of the model. In order to transform these vertices into the next stage, i.e. __World space__, we using something called a __Model matrix__. This matrix, when applied to the any vertex, brings that vertex into a space relative to the world we a trying to represent.

Next, we have another transformation into something called __View space__. View space is essentially the world moved to revolve around where your camera is. For example, imagine you are holding a camera, and walking towards an object. In the camera itself, it appears as if the object is getting closer to you. In a sense, relative to the camera, that is what is happening! With the __View matrix__ we apply a transformation to everything in the world to account for the current viewer's position and orientation. As it turns out, this is just the inverse of the tranformation to take the camera into world space!

After the vertices have been moved to view space, we do something apply something called the __Projection matrix__. The Projection matrix transforms each vertex into the __Normalized device coordinate__ system. This coordinate system is essentially a 2 by 2 by 1 rectangle, where x and y are the position on a normalized screen, and z is the distance from the camera. This allows us to produce effects such as perspective, where the further an object is, the smaller the object becomes.

Quick note here: the projection transformation moves the vertices in to a __Left handed__ coordinate system. Point forward with you index finding on your left hand and you will have the same axes as in the right hand rule, but with higher z being further away.

While in this coordinate system, a process known as __Clipping__, where triangles that intersect the edge of the screen are subdivided to only include the portion on screen, is done to reduce the amount of pixels that need to be considered in the next stage.

Next, we have __Viewport transformation__. All this does is take into account our current viewport/window and transforms the vertices in our device normal coordinate system onto this scaled screen space. 

Finally, we have a process called __Rasterization__. We determine all the pixels inside a triangle, and compute the color that should be associated with that pixel. While this is happening, a depth test is occuring to see whether the newly drawn vertex is actually behind a previously drawn vertex. This is done by having a buffer that stores the depth associated with the pixel last drawn on the framebuffer. If the depth is smaller (i.e. the pixel is closer to the viewer), the new depth is set, and the pixel is drawn. Otherwise, we ignore the pixel.

After all that is said and done, we have ourselves a pretty picture!

## Modern OpenGL

Now, using the modern OpenGL API, we will attempt to recreate the fixed pipeline. First comes the task of sending over vertices. To do so, we use something called a __Vertex Buffer__ object. One can think of vertex buffer objects simply as a giant array of values that reside on the GPU.

For our purposes, we want to create two vertex buffers:
 - One to store the actual vertex data
 - Another to store the order of vertices to draw

Place the following under `GL setup code`.

```cpp
GLuint position_buffer = 0u; 
GLuint element_buffer = 0u; 
glGenBuffers(1, &position_buffer);
glGenBuffers(1, &element_buffer);
const GLfloat cube_vertices [] = {
    -1.f,  1.f,  1.f,
     1.f,  1.f,  1.f,
     1.f,  1.f, -1.f,
    -1.f,  1.f, -1.f,
    -1.f, -1.f,  1.f,
     1.f, -1.f,  1.f,
     1.f, -1.f, -1.f,
    -1.f, -1.f, -1.f
};
const GLuint cube_indices [] = {
    0, 1, 2, 0, 2, 3,
    7, 6, 5, 7, 5, 4,
    4, 5, 1, 4, 1, 0,
    5, 6, 2, 5, 2, 1,
    6, 7, 3, 6, 3, 2,
    7, 4, 0, 7, 0, 3
};
glBindBuffer(GL_ARRAY_BUFFER, position_buffer);
glBufferData(GL_ARRAY_BUFFER, sizeof(cube_vertices), cube_vertices, GL_STATIC_DRAW);
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, element_buffer);
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(cube_indices), cube_indices, GL_STATIC_READ);
```

This simply defines 2 arrays (one for positions, another for elements) on the CPU and sends them to the GPU through these Vertex Buffer objects.

Now, we need to define what these arrays mean to OpenGL. To do this, we use a structure called the __Vertex Array__ object. Not to be confused with Vertex Buffer objects, which store an array of bytes on the GPU, the Vertex Array object stores metadata about attribute arrays, including the format of the data, as well as which buffers stores the data. Attribute arrays can store a variety of information, but in our case, we only need them to store the positions. 

Add the following code below the buffer code:

```cpp
GLuint vertex_array = 0u;
glGenVertexArrays(1, &vertex_array);
glBindVertexArray(vertex_array);
glEnableVertexAttribArray(0);
// Position buffer already bound
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, 0); 
```

Note, we do not specify the format of the elements. That is done in a later call. 

Next, we need to define the Model, View, and Projection matrices. For this purpose, we will use a library called GLM, which provides some nice methods to do this for us. On the includes section, append:

```cpp
#include <glm/glm.hpp>
#include <glm/gtc/type_ptr.hpp>
#include <glm/gtc/matrix_transform.hpp>
```

Let's define the model matrix first. For now, we probably do not want to move our cube just yet, so we'll define the model matrix as the identity matrix.

```cpp
glm::mat4 model {1.f};
```

Next, for our view matrix, we want to put the camera back a little, and point it towards our cube (i.e. the origin). To do this, we use the `glm::lookAt` method. This method takes in three parameters. The first is the position of the camera; the second is the target of the camera; the third is the upward direction of the camera.

```cpp
glm::mat4 view = glm::lookAt(
    glm::vec3{0.f, 5.f, 10.f},
    glm::vec3{0.f, 0.f, 0.f},
    glm::vec3{0.f, 1.f, 0.f});
```

Finally, we want to define the projection matrix. We use `glm::perspective` to define it. This method takes in four parameters. The first is the field of view in the Y-direction; the second the aspect ratio between the X and Y axes; the third is how near triangles can be before we clip them out; the fourth is how far triangles can be before we clip them out.

```cpp
float aspect = static_cast<float>(window_width) / window_height;
glm::mat4 projection = glm::perspective(1.f, aspect, 0.1f, 100.f);
```

Next, we need to define the transformations applied to the vertices. We do this in something called a __Vertex shader__. Add the following code after the matrix logic:

```cpp
const GLchar* vertex_shader_source =
    "#version 330 core\n"
    "layout(location=0) in vec3 position;\n"
    "uniform mat4 model;\n"
    "uniform mat4 view;\n"
    "uniform mat4 projection;\n"
    "void main() { gl_Position = projection * view * model * vec4(position, 1); }\n";
GLint vertex_shader_source_length = strlen(vertex_shader_source);
GLuint vertex_shader = glCreateShader(GL_VERTEX_SHADER);
glShaderSource(vertex_shader, 1, &vertex_shader_source, &vertex_shader_source_length);
glCompileShader(vertex_shader);
GLint is_vertex_shader_compiled = 0;
glGetShaderiv(vertex_shader, GL_COMPILE_STATUS, &is_vertex_shader_compiled);
if (!is_vertex_shader_compiled) {
    std::cerr << "Failed to compile vertex shader" << std::endl;
    glfwTerminate();
    return -1;
}
```

Note, in the vertex shader, all we do is apply all the transformations in the pipeline in order.

Next we need to define what color each pixel should be. We define this in the __Fragment shader__. Add the following code afterwards:

```cpp
const GLchar* fragment_shader_source =                                                                                                                                    
    "#version 330 core\n"
    "out vec4 frag_color;\n"
    "void main() { frag_color = vec4(0.4, 0.6, 1., 1.); }\n";
GLint fragment_shader_source_length = strlen(fragment_shader_source);
GLuint fragment_shader = glCreateShader(GL_FRAGMENT_SHADER);
glShaderSource(fragment_shader, 1, &fragment_shader_source, &fragment_shader_source_length);
glCompileShader(fragment_shader);
GLint is_fragment_shader_compiled = 0;
glGetShaderiv(fragment_shader, GL_COMPILE_STATUS, &is_fragment_shader_compiled);
if (!is_fragment_shader_compiled) {
    std::cerr << "Failed to compile fragment shader" << std::endl;
    glfwTerminate();
    return -1;
}
```

Next, we need to create a __Shader Program__ that ties these two shaders together. We do this with the following code:

```cpp
GLuint shader_program = glCreateProgram();                                                                                                                                
glAttachShader(shader_program, vertex_shader);
glAttachShader(shader_program, fragment_shader);
glLinkProgram(shader_program);
GLint is_shader_program_linked = 0;
glGetProgramiv(shader_program, GL_LINK_STATUS, &is_shader_program_linked);
if (!is_shader_program_linked) {
    std::cerr << "Failed to link shader program" << std::endl;
    glfwTerminate();
    return -1;
}
```

Next, we need to define how to send our model, view, and projection matrices. We do this using something called __Uniforms__, which act as an ID for variables in the shaders.

```cpp
GLuint model_location = glGetUniformLocation(shader_program, "model");                                                                                                    
GLuint view_location = glGetUniformLocation(shader_program, "view");
GLuint projection_location = glGetUniformLocation(shader_program, "projection");
```

After that, we want to specify the size of our viewport...

```cpp
glViewport(0, 0, window_width, window_height); 
```

and enable depth testing.

```cpp
glEnable(GL_DEPTH_TEST);
```

Cool, now that all of that is setup, we can move onto the `Interest graphics` part of this. As it turns out, while there is a lot of setup, drawing in modern OpenGL is a breeze. Simply add the following code below the `Interesting graphics` comment.

```cpp
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);                                                                                                                       
glUseProgram(shader_program);
glBindVertexArray(vertex_array);
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, element_buffer);
glUniformMatrix4fv(model_location, 1, GL_FALSE, glm::value_ptr(model));
glUniformMatrix4fv(view_location, 1, GL_FALSE, glm::value_ptr(view));
glUniformMatrix4fv(projection_location, 1, GL_FALSE, glm::value_ptr(projection));
glDrawElements(GL_TRIANGLES, 36, GL_UNSIGNED_INT, 0); 
```

Compile and run. You should be able to see a blue cube.

Finally, just for fun, we'll make the cube rotate. Add the following line after the `glfwSwapBuffers` call:

```cpp
model = glm::rotate(glm::mat4{1.f}, 0.01f, glm::vec3{0.f, 1.f, 0.f}) * model;
```

This is what the final code should look like:

```cpp
#include <iostream>
#include <cstring>
#include <GL/glew.h>
#include <GLFW/glfw3.h>
#include <glm/glm.hpp>
#include <glm/gtc/type_ptr.hpp>
#include <glm/gtc/matrix_transform.hpp>

int window_width = 800;
int window_height = 600;
const char* window_title = "Quick and Dirty";
GLFWwindow* window = nullptr;

int main(int argc, char** argv)
{
    if (!glfwInit()) {
        std::cerr << "Failed to initialize GLFW" << std::endl;
        return -1;
    }
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_DOUBLEBUFFER, 1);
    window = glfwCreateWindow(window_width, window_height, window_title, nullptr, nullptr); 
    if (!window) {
        std::cerr << "Failed to create window" << std::endl;
        glfwTerminate();
        return -1;
    }
    glfwMakeContextCurrent(window);
    glewExperimental = 1;
    if (glewInit() != GLEW_OK) {
        std::cerr << "Failed to initialize GLEW" << std::endl;
        glfwTerminate();
        return -1;
    }
    glGetError();
    // GL setup code
    GLuint position_buffer = 0u;
    GLuint element_buffer = 0u;
    glGenBuffers(1, &position_buffer);
    glGenBuffers(1, &element_buffer);
    const GLfloat cube_vertices [] = {
        -1.f,  1.f,  1.f,
         1.f,  1.f,  1.f,
         1.f,  1.f, -1.f,
        -1.f,  1.f, -1.f,
        -1.f, -1.f,  1.f,
         1.f, -1.f,  1.f,
         1.f, -1.f, -1.f,
        -1.f, -1.f, -1.f
    };
    const GLuint cube_indices [] = {
        0, 1, 2, 0, 2, 3,
        7, 6, 5, 7, 5, 4,
        4, 5, 1, 4, 1, 0,
        5, 6, 2, 5, 2, 1,
        6, 7, 3, 6, 3, 2,
        7, 4, 0, 7, 0, 3
    };
    glBindBuffer(GL_ARRAY_BUFFER, position_buffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(cube_vertices), cube_vertices, GL_STATIC_DRAW);
    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, element_buffer);
    glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(cube_indices), cube_indices, GL_STATIC_READ);
    GLuint vertex_array = 0u;
    glGenVertexArrays(1, &vertex_array);
    glBindVertexArray(vertex_array);
    glEnableVertexAttribArray(0);
    // Position buffer already bound
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, 0);
    glm::mat4 model {1.f};
    glm::mat4 view = glm::lookAt(
        glm::vec3{0.f, 5.f, 10.f},
        glm::vec3{0.f, 0.f, 0.f},
        glm::vec3{0.f, 1.f, 0.f});
    float aspect = static_cast<float>(window_width) / window_height;
    glm::mat4 projection = glm::perspective(1.f, aspect, 0.1f, 100.f);
    const GLchar* vertex_shader_source =
        "#version 330 core\n"
        "layout(location=0) in vec3 position;\n"
        "uniform mat4 model;\n"
        "uniform mat4 view;\n"
        "uniform mat4 projection;\n"
        "void main() { gl_Position = projection * view * model * vec4(position, 1); }\n";
    GLint vertex_shader_source_length = strlen(vertex_shader_source);
    GLuint vertex_shader = glCreateShader(GL_VERTEX_SHADER);
    glShaderSource(vertex_shader, 1, &vertex_shader_source, &vertex_shader_source_length);
    glCompileShader(vertex_shader);
    GLint is_vertex_shader_compiled = 0;
    glGetShaderiv(vertex_shader, GL_COMPILE_STATUS, &is_vertex_shader_compiled);
    if (!is_vertex_shader_compiled) {
        std::cerr << "Failed to compile vertex shader" << std::endl;
        glfwTerminate();
        return -1;
    }
    const GLchar* fragment_shader_source =
        "#version 330 core\n"
        "out vec4 frag_color;\n"
        "void main() { frag_color = vec4(0.4, 0.6, 1., 1.); }\n";
    GLint fragment_shader_source_length = strlen(fragment_shader_source);
    GLuint fragment_shader = glCreateShader(GL_FRAGMENT_SHADER);
    glShaderSource(fragment_shader, 1, &fragment_shader_source, &fragment_shader_source_length);
    glCompileShader(fragment_shader);
    GLint is_fragment_shader_compiled = 0;
    glGetShaderiv(fragment_shader, GL_COMPILE_STATUS, &is_fragment_shader_compiled);
    if (!is_fragment_shader_compiled) {
        std::cerr << "Failed to compile fragment shader" << std::endl;
        glfwTerminate();
        return -1;
    }
    GLuint shader_program = glCreateProgram();
    glAttachShader(shader_program, vertex_shader);
    glAttachShader(shader_program, fragment_shader);
    glLinkProgram(shader_program);
    GLint is_shader_program_linked = 0;
    glGetProgramiv(shader_program, GL_LINK_STATUS, &is_shader_program_linked);
    if (!is_shader_program_linked) {
        std::cerr << "Failed to link shader program" << std::endl;
        glfwTerminate();
        return -1;
    }
    GLuint model_location = glGetUniformLocation(shader_program, "model");
    GLuint view_location = glGetUniformLocation(shader_program, "view");
    GLuint projection_location = glGetUniformLocation(shader_program, "projection");
    glViewport(0, 0, window_width, window_height);
    glEnable(GL_DEPTH_TEST);
    while (!glfwWindowShouldClose(window)) {
        glfwPollEvents();
        // Interesting graphics
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
        glUseProgram(shader_program);
        glBindVertexArray(vertex_array);
        glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, element_buffer);
        glUniformMatrix4fv(model_location, 1, GL_FALSE, glm::value_ptr(model));
        glUniformMatrix4fv(view_location, 1, GL_FALSE, glm::value_ptr(view));
        glUniformMatrix4fv(projection_location, 1, GL_FALSE, glm::value_ptr(projection));
        glDrawElements(GL_TRIANGLES, 36, GL_UNSIGNED_INT, 0);
        glfwSwapBuffers(window);
        model = glm::rotate(glm::mat4{1.f}, 0.01f, glm::vec3{0.f, 1.f, 0.f}) * model;
    }
    glfwTerminate();
    return 0;
}
```

![Final result](http://i.imgur.com/AWVH2X6.png)
