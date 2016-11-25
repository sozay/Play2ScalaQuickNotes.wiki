
    import javax.inject.Inject
    import org.sedis.Pool
    import play.api.Logger
    import javax.inject.Singleton


    object CacheTools {

      object CacheManager
      {
        val cacheManager = play.api.Play.current.injector.instanceOf(classOf[CacheManager])
        def lSet(key: String,message: String)
        {
          cacheManager.redisCli.withJedisClient(client => client.lpush(key,message))
        }

        def set(key: String,message: String)
        {   
          cacheManager.redisCli.withJedisClient(client => client.append(key,message))
        }   

        def get(key: String): Option[String] = 
        {   
          Option[String](cacheManager.redisCli.withJedisClient(client => client.get(key)))
        }
      }

      class CacheManager @Inject()(sedisPool: Pool){
        private val redisCli = sedisPool
      }
    }


    object WebMethod extends ActionBuilder[Request] {
      
      @Inject implicit val mat: Materializer = null

      def invokeBlock[A](request: Request[A], block: (Request[A]) => Future[Result]) = {
        val startTime = System.currentTimeMillis    
        val strBody = request.body.asInstanceOf[AnyContentAsJson].json.toString()
            
        val useCaching = false    

        var hashKey = "temporaryKey"
        val cached = useCaching match {
          case true => {
            hashKey = md5(strBody)    
            CacheManager.get(hashKey)        
          }
          case _ => None
        }    
        
        cached match
        {
          case None => {
            var response = block(request)    
            response.onSuccess { 
              case result =>               
                  result.body.consumeData.map{ body => 
                    val endTime = System.currentTimeMillis
                    val jsonBody = body.decodeString("utf-8")               
                    
                    if(useCaching)
                      CacheManager.set(hashKey,jsonBody)
                  }
            }
            response
          }
          case Some(body) => responseWrapper(body)
        }
      }

      def responseWrapper(jsonBody: String): Future[Result] = {    
        return Future.successful(play.api.mvc.Result(
                  ResponseHeader(200,Map("Content-Type" -> "application/json")),
                  play.http.HttpEntity.fromString(jsonBody,"utf-8").asScala()
                ))
      }

      def md5(s: String) = {
       new String(MessageDigest.getInstance("MD5").digest(s.getBytes),"UTF-8")
      }
    }
