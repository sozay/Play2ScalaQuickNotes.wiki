      @Inject implicit val mat: Materializer = null

      def invokeBlock[A](request: Request[A], block: (Request[A]) => Future[Result]) = {
        val startTime = System.currentTimeMillis
          LogManager.log(request.body.asInstanceOf[AnyContentAsJson].json.toString())
          var response = block(request)        
        
          response.onSuccess { case result => 
            result.body.consumeData.map{ body => 
              val endTime = System.currentTimeMillis
                val jsonBody = body.decodeString("utf-8")
                //LogManager.debug(s"corticon response time:${endTime-startTime}")
                LogManager.log(jsonBody)
              }
          }
        response
      }
    }

On controller side:

    def index = WebMethod.async {