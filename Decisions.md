# Decisions

There is a set of reusable components in `shared/components` such as Button, Image, Card, among others. Those are component which would be used among the application and they are dumb ones. Most of them they are only styled components, but some they involve also html. These last ones are more complex.

Regarding the modules, I decided to created two different ones. 
Firstly, one regarding to the fetch of the photos (search and load more actions) which contains two different components. One for search photos and another to load more photos. Both are connected the same action and consequently to the same reducer, because they update the photos state (placed on `search` key on the state object). I could use two different reducers (and even modules), but that meant put more complexity to a simple application. I think is about "taste". Anyway, the store is using `combineReducers` to leave this door open in case of need to add more reducers.
Secondly, the other module, involves the visualisation of the photos. It only has one component which is a photo list to see the current photos. So it connects to the state to retrieve the current photos. Eventually, will re-render when SearchPhotos and/or LoadMorePhotos (both from the other module) change the state.
As I explained in Architecture page, I didn't create a page to put all these components because is not need to use a router (again will give more unnecessary complexity) so those are in App component directly.
