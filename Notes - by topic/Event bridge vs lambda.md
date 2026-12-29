| Feature              | Amazon EventBridge                                        | AWS Lambda                                      |
| -------------------- | --------------------------------------------------------- | ----------------------------------------------- |
| **What it is**       | Event bus (routing service)                               | Serverless compute (execution service)          |
| **Primary role**     | Routes events between services                            | Runs code in response to events                 |
| **Core function**    | Event filtering, matching, and delivery                   | Execute business logic                          |
| **Code execution**   | ❌ No                                                      | ✅ Yes                                           |
| **Triggers**         | Receives events from AWS services, SaaS apps, custom apps | Triggered by EventBridge, S3, API Gateway, etc. |
| **Use case**         | Event-driven architecture, decoupling services            | Processing data, backend logic, automation      |
| **Example**          | “When EC2 stops → send event to target”                   | “When EC2 stops → run code to clean resources”  |
| **Integration**      | Connects multiple AWS services                            | Works as a target of many services              |
| **Scalability**      | Fully managed, auto-scales for events                     | Fully managed, auto-scales for execution        |
| **Pricing model**    | Pay per event                                             | Pay per execution time + requests               |
| **State management** | Stateless (just passes events)                            | Stateless (unless using external storage)       |
| **Customization**    | Rules (event patterns)                                    | Code (Python, Node.js, etc.)                    |


