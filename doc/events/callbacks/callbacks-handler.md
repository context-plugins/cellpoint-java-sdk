## Callbacks Handler



## Events

Events available in this group. Subscribe to receive webhook notifications when these events occur.

| Name | Description |
|  --- | --- |
| [completion](../../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## SDK Usage Example

```java
package com.example.eventslistener;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import javax.servlet.http.HttpServletRequest;
import java.text.MessageFormat;
import java.util.Collections;
import java.util.stream.Collectors;
import app.cellpoint.us.api.payments.events.callbacks.CallbacksHandler;
import app.cellpoint.us.api.payments.events.callbacks.CallbacksParsingResult;
import app.cellpoint.us.api.payments.http.request.HttpRequest;
import app.cellpoint.us.api.payments.models.OrderPaymentSummary;

@RestController
public class CallbacksController {

    @PostMapping("/callbacks")
    public ResponseEntity<String> receiveEvent(
            HttpServletRequest request,
            @RequestBody(required = false) String body) {

        // Create the HttpRequest from the incoming Request
        HttpRequest httpRequest = HttpRequest.fromHttpServletRequest(
                Collections.list(request.getHeaderNames()).stream().collect(Collectors.toMap(
                        h -> h,
                        h -> Collections.list(request.getHeaders(h))
                )),
                request.getParameterMap(),
                request.getRequestURL(),
                request.getQueryString(),
                request.getMethod(),
                body
        );

        String result = CallbacksHandler.parseEventAsync(httpRequest).thenApply(callbacksParsingResult ->
            callbacksParsingResult.matchSome(new CallbacksParsingResult.SomeCases<String>() {
                @Override
                public String completion(OrderPaymentSummary completion) {
                    return MessageFormat.format("Completion event received {0}", completion.toString());
                }

                @Override
                public String unknown() {
                    return "Unknown event received";
                }

            })
        ).join();

        return ResponseEntity.status(200).body(result);
    }
}
```

