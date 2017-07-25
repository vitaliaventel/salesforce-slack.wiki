# Slack API: https://api.slack.com/incoming-webhooks

Follow next steps:
1. Create a webhook
Go to https://api.slack.com/ and create new app. Configure your application and click Incoming Webhook.
![](https://lh5.googleusercontent.com/vc9rP_xUgCD8apHhMDLEVBaAKNu8NYeC1hM8vxLr5tAFRVCVxZDxcYlZZoHZidl4rgVsd-Dpx9SIYag=w1366-h662)

![](https://lh5.googleusercontent.com/a6lqB-giLXMtYLq9DaKq-FK157w5_mKDnvsN1e-VXosXfPx3ZqCGOJOfMFKoSln-tXIiOwiZiHT5lQA=w1366-h662)

You will receive SLACK_URL, copy this link we need it in next step.

2. Create Apex class, we will use it in process builder for notification to slack.
Example: class to post created account in Salesforce to Slack.

`public with sharing class AccountCreateSlack {`

    private static final String SLACK_URL = 'https://hooks.slack.com/services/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';

    public class Acc {

        @InvocableVariable(label='Name')
        public String accountName;

    }

    @InvocableMethod(label='Post to Slack(Account)')
    public static void postToSlack(List<Acc> accs) {
        Acc a = accs[0];
        Map<String, Object> msg = new Map<String, Object>();
        if(accs.size() == 1){
            msg.put('text', 'The following account has created: \n' + a.accountName);
            msg.put('mrkdwn', true);
        }else{
            msg.put('text', 'The following accounts has created: \n' + 'Total size: ' + accs.size() + '\n One of them: ' + a.accountName);
            msg.put('mrkdwn', true);
        }
        String body = JSON.serialize(msg);
        System.enqueueJob(new QueueableSlackCall(SLACK_URL, 'POST', body));
    }

    public class QueueableSlackCall implements System.Queueable, Database.AllowsCallouts {
        private final String url;
        private final String method;
        private final String body;

        public QueueableSlackCall(String url, String method, String body) {
            this.url = url;
            this.method = method;
            this.body = body;
        }

        public void execute(System.QueueableContext ctx) {
            HttpRequest req = new HttpRequest();
            req.setEndpoint(url);
            req.setMethod(method);
            req.setBody(body);
            Http http = new Http();
            http.send(req);
        }
    }
`}`

3. Create a process in Process Builder
![](https://lh6.googleusercontent.com/aN_6xzZJ_LJOP2BBvmatKBi3klrYn-uXuzDkUPSk9-k0e4z15B_dX2ZIRhpKsSQOx_bggY-lbiEj6Eo=w1366-h662)

Action details:
![](https://lh4.googleusercontent.com/dIJrBYA6v1Qf1jVJeyEkCwxdApuf7n1Q4W47pjtIRXY2WCC0WQExX3_m3aJYrlPVNeQ8ynK0q-KAAzs=w1366-h662)
