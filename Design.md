The following wiki page was created to document our projects design.

**Used design patterns:**
* Singleton pattern (when require used in NodeJS)
* Prototype pattern (used at the Javascript class definitions)
* Middleware pattern(used by express)?? Nah, not really
* Should we use Mixin(inheritance) pattern at AnimatableVoronoi?
Edit: 2016.12.12 There is no need to extend the base Voronoi class


**Classes:**<br>
Server: <br>
1. App -> handles the http requests and dispatches them to the Routers<br>
2. Router<<interface>> -> Managing all type of routers as one<br>
3. Voronoi -> Connects the Session, WebSocket and SimulatableVoronoi<br>
4. Statistics -> Collecting all the results into one<br>
5. SimulatableVoronoi -> Deals with the simulation stuff, also creating statistics<br>
6. WebSocket -> Deals with the huge data transfer<br>
Client:<br>
7. AnimatableVoronoi -> Class responsible to display the Voronoi diagram<br>
Common:<br>
8. VoronoiPaperJS -> Used by Voronoi and AnimatableVoronoi in order to compute the diagram<br><br>

**Class diagram**
[[images/Design.jpg]]

<br>

**Sequence diagram** of the **simulation process** -> Issue #18 (Voronoi - Animation): <br>
As a user, I would like to see the mutation in an animated style.
[[images/Simulation process.png]]