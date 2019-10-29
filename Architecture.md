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

All code for the application layer is in the app directory. While all modules have a directory in the modules directory. 
The shared folder is used for code which is able to be reusable through all the application. Inside it, will find utils/ and components/. The last ones are reusable UI components (e.g. button) that do not rely on business logic.
Finally in assets we will find images/gifs/etc.
The application uses styled-components, so either the styles are in shared/components/ or in the modules folders. Anyway, this can be extended and add another folder this, for example styles/
Below is the diagram of that structure. We don't have a router set it, but is all set to add one (e.g. React-Router). The entry point is the App Component, which have the necessary module components. There was no need to add a routing to this small application.

![High-level architecture](https://github.com/guzman-porro/photos-search/blob/master/documentation-assets/high-level-architecture.png)

# Detailed architecture

![Detailed architecture](https://github.com/guzman-porro/photos-search/blob/master/documentation-assets/detailed-architecture.png)



)
