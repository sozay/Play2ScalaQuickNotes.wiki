
remember, the requests don't comes action compositions or filter interceptors layers when used default caching

    import play.api.cache.Cached

    @Singleton
    class HomeController @Inject() (cached: Cached,ws: WSClient) extends Controller {

     def index = cached("home") {Action {
        Ok("Your new application is ready.")
      }}
