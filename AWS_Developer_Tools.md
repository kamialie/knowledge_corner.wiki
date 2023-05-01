# Contents

+ [X-Ray](#x-ray)

# X-Ray

Distributed tracing system. Helps to analyze and debug distributed
applications. Provides complete view of requests, filters visual data across
payloads, functions, traces, APIs, and more.

Integrates with many AWS services, such as `EC2`, `ECS`, `ELB`, `Lambda`,
`SNS`, and so on, and can also be integrated within the applications written in
Java, Node.js, Python, .NET, Go, and Ruby. Automatically captures API calls
metadata made to AWS services with AWS SDK. X-Ray agent needs to be installed
on `EC2`, and application needs to use AWS SDK in order to send trace data.
For applications running in containers in `ECS` X-Ray agent needs to run in a
separate container.

_Service map_ is a visual representation of an application - various parts that
communicate with each other via HTTP.

_Annotations_ are additional data about request that can be recorded alongside
it. It is a key-value pairs that are indexed that can later be filtered and
searched.
