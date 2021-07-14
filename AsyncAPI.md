It explains how to create an **AsyncAPI** specifications together with **Cloudevents**. New standards such as **CloudEvents** or **AsyncAPI** have emerged to address the need to describe events in a structured format. They are complementary standards.

**CloudEvents** is a specification for describing event data in common formats to provide interoperability across services, platforms and systems. **CloudEvents** specification is focused on events and defines a common set of attributes to the event.

## Event-driven APIs with AsyncAPI

Events connect microservices. The events allow us to decouple functions in space and time and make cloud-native applications more resilient and elastic. In an event driven architecture, there is not direct communication through the applications; therefore, there is not a client/server paradigm. Each application component publishes and consumes

## AsyncAPI Sections



## AsyncAPI examples

<details>
  <summary>Basic</summary>

 ### Simple AsyncAPI

* https://gist.github.com/dalelane/bc8e0b07b17b02fff12e1c46c0213ed5
* https://www.youtube.com/watch?v=Ni5tCY9r0TY&t=4s
</details>

<details>
  <summary>Tools</summary>

### AsyncAPI Tools 
* [AsyncAPI diff](https://github.com/asyncapi/diff) is a library that compares two AsyncAPI Documents and provides information about the differences by pointing out explicitly information like breaking changes.
* [AsyncAPI optimizer](https://github.com/asyncapi/optimizer/)
* [AsyncAPI Simulation](https://github.com/asyncapi/fluffy-robot)
* [AsyncAPI CLI](https://github.com/asyncapi/cli)
</details>

## References

* [Other ways to use Asyncapi documents](https://community.ibm.com/community/user/integration/blogs/dale-lane1/2021/04/19/other-ways-to-use-asyncapi-documents)
* [Simulating cloudevents asyncapi and microcks](https://developers.redhat.com/articles/2021/06/02/simulating-cloudevents-asyncapi-and-microcks)
* [Describing Kafka with AsyncAPI](https://dalelane.co.uk/blog/?p=4219)