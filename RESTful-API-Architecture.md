To implement new Resources you have to keep a specific architecture. Simplified it looks like

`API <--> Service <--> DAO <--> DataSource`

The API ist just the entry point for requests and provides the public interface.

```java
@Path("/exampleResource")
public class Sessions extends BaseResource {

    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public Response getResource(
            @BeanParam SomeBeanParam param
    ) {
        //calls the specific service of this resource
        return new ExampleResourceService(param.getParam1(), param.getParam2()).getResource();
    }
}
``` 

