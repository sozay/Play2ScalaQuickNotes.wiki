    @Singleton
    class LogManager @Inject()(sedisPool: Pool)
    {
      def debug(message: String)
      {
        Logger.debug(message);    
      }

      def log(message: String)
      {
        sedisPool.withJedisClient(client => client.lpush("logs",message))
      }
    }