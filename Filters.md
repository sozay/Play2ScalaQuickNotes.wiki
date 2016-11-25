https://www.playframework.com/documentation/2.5.x/ScalaHttpFilters


    import javax.inject.Inject
    import akka.stream.Materializer
    import play.api.Logger
    import play.api.mvc._
    import scala.concurrent.{ExecutionContext, Future}

    class LogFilter @Inject() (implicit val mat: Materializer, ec: ExecutionContext) extends Filter {

      def apply(nextFilter: RequestHeader => Future[Result])
               (requestHeader: RequestHeader): Future[Result] = {

        val startTime = System.currentTimeMillis

        nextFilter(requestHeader).map { result =>

          val endTime = System.currentTimeMillis
          val requestTime = endTime - startTime

          Logger.info(s"${requestHeader.method} ${requestHeader.uri} took ${requestTime}ms and returned ${result.header.status}")

          result.withHeaders("Request-Time" -> requestTime.toString)
        }
      }


note: nextFilter means curry function, next action in filter chain