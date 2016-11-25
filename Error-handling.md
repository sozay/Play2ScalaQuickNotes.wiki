    @Singleton
    class ErrorHandler extends HttpErrorHandler {

      def onClientError(request: RequestHeader, statusCode: Int, message: String) = {    
        Future.successful{
          Logger.debug(s"ERROR Client:$message")
          Status(statusCode)("A client error occurred: " + message)
        }    
      }

      def onServerError(request: RequestHeader, exception: Throwable) = {    
        Future.successful{
          Logger.debug("Error server:"+exception.getMessage)
          InternalServerError("A server error occurred: " + exception.getMessage)
        }
      }
    }

