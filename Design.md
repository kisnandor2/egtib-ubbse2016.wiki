The following wiki page was created to document our projects design.

**Used design patterns:**
* Singleton pattern (when require used in NodeJS)
* Prototype pattern (used at the Javascript class definitions)
* Middleware pattern(used by express)?? Nah, not really
* Should we use Mixin(inheritance) pattern at AnimatableVoronoi?

**Classes:**
Server: 
1. App -> handles the http requests and dispatches them to the Routers
2. Router<<interface>> -> Managing all type of routers as one
3. Voronoi -> Deals with the simulation stuff, also creating statistics
4. Statistics -> Collecting all the results into one
Client:
5. AnimatableVoronoi -> Class responsible to display the Voronoi diagram
Common:
6. VoronoiPaperJS -> Used by Voronoi and AnimatableVoronoi in order to compute the diagram

**Class diagram**
[[images/Design.jpg]]

**Sequence diagram** of the simulation process -> Issue #18 (Voronoi - Animation): <br>
As a user, I would like to see the mutation in an animated style.
[[images/Simulation process.png]]