The idea of this document is explained through a few words and images how is the architecture of the application.

# High level architecture
The application follow the following project structure:
```
src/
   app/
   assets/
   shared/
   modules/
```

All code for the application layer is in the `app/`. While all modules have a directory in the modules directory. 
The shared folder is used for code which is able to be reusable through all the application. Inside it, will find `utils/` and `components/`. The last ones are reusable UI components (e.g. button) that do not rely on business logic.
Finally in assets we will find images/gifs/etc.
The application uses styled-components, so either the styles are in `shared/components/` or in the modules folders. Anyway, this can be extended and add another folder this, for example `styles/`.
Below is the diagram of that structure. We don't have a router set it, but is all set to add one (e.g. React-Router). The entry point is the App Component, which have the necessary module components. There was no need to add a routing to this small application.

![High-level architecture](https://github.com/guzman-porro/photos-search/blob/master/documentation-assets/high-level-architecture.png)

# Detailed architecture

First, let's look at a more detailed architectural diagram, as shown below. In this diagram, I have zoomed in on the application layer but also zoomed in on a module. The application layer is the core of our front-end application, so let's explain it first.

![Detailed architecture](https://github.com/guzman-porro/photos-search/blob/master/documentation-assets/detailed-architecture.png)

The application layer comprises two parts: a store and a client-side API. The store is our global application state. This state holds data accessible by different modules at the same time. I perform this store using Redux and Redux Thunk. It was no need to use more sophisticated technologies to manage the side effects like Redux Saga, Redux Promises, etc. 
We have a client API (Flickr Client). So in a few words, the actions located in each module directory (explanation of structure later) will perform flickr api call and dispatch action creators. Those will update the store and consequently updating the components which are using those actions.

The app directory has the following structure:
```
app/
  store/
  api/
```

Finally, the module can involve routing, pages, components and actions (actions, action-types, action-creators). So basically, as I said before is no point for routing or pages, each module will be one or more components which used actions to update or fetch or both the state of the store and show desire functionality.

To sum up, all this guarantees a scalable and maintainable front-end architecture.