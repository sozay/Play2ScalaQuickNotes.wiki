Used https://github.com/playframework/play-plugins/tree/master/redis companent

    ..
    import javax.inject.Inject
    import org.sedis.Pool

    @Singleton
    class LogFilter @Inject()(sedisPool: Pool)(
        implicit override val mat: Materializer,
        exec: ExecutionContext) extends Filter {

      override def apply(nextFilter: RequestHeader => Future[Result])
               (requestHeader: RequestHeader): Future[Result] = {
        
        val startTime = System.currentTimeMillis

        nextFilter(requestHeader).map { result =>
          
          val endTime = System.currentTimeMillis
          val requestTime = endTime - startTime
          
          Logger.debug(s"${requestHeader.method} ${requestHeader.uri} took ${requestTime}ms and returned ${result.header.status}")
          
          result.body.consumeData.map{ body => 
                  val jsonBody = body.decodeString("utf-8")
                   sedisPool.withJedisClient(client => client.lpush("logs",jsonBody))
          }
          result.withHeaders("Request-Time" -> requestTime.toString)
        }
      }
    }