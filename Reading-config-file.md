Takes parameters from application.conf


    class HomeController @Inject() (configuration: play.api.Configuration) extends Controller {
      def config = Action {
        Ok(configuration.underlying.getString("db.driver"))
      }
    }
