    val jsonResp = Json.parse(jsonBody)
    val amount = (jsonResp \ "Objects").as[Seq[JsObject]].head \ "shoppingCart" \ "totalAmount"       
         amount match {
              case JsDefined(v) => Logger.debug(s"time: ${requestTime.toString} Amount = ${v.toString}")
              case undefined: JsUndefined => println(undefined.validationError)
         }