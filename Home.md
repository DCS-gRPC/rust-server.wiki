# What is DCS-gRPC?

DCS-gRPC allows you to remotely interact with the scripting environment on a running DCS mission. 

This allows scripters to move code, that previously _had_ to run inside the DCS server process, _outside_ of the process. This allows for complex code to be executed with less performance impact on the DCS server itself.

For example: Instead of having an IADS (Integrated Air Defence System) script running inside the DCS process it can do all the detection calculations externally and then only has to tell the DCS mission to turn SAM sites on and off. 

Another advantage of using an RPC system is that the scripter has a much greater choice in what scripting language they use. Instead of having to use Lua they can choose to use Python, JavaScript, C#, Java, Ruby and any language supported by [gRPC](https://grpc.io/)

## Sounds nice. But is this relevant to me?
DCS-gRPC is aimed at scripters, mission makers, application developers and multiplayer server-admins who wish to add functionality to their servers and missions while limiting the performance impact or not having to learn lua. We have already implemented a number of APIs that cover a wide variety of use-cases and are adding more as time goes on. For a list of currently implemented APIs have a look at our [API Documentation](https://github.com/DCS-gRPC/rust-server/wiki#api-documentation=) which is also available in the `Docs` folder of the download.

Adding new APIs can be done quite easily by anyone as it is 95% lua code and just a bit of Rust boilerplate code. See [this commit](https://github.com/DCS-gRPC/rust-server/commit/ee984b693ea6fe6f84566df58e69b949c3240a16) for an example.

## Are there any existing client applications?

Yes, see the [Client Applications](Sample-Applications) page

# Documentation

## Versioning Policy

While we are trying to minimise backwards-incompatible API changes we are not making any guarantees until the server reaches version 1.0.0. while it is in the 0.x version you should be prepared to rebuild the `.protos` and make changes to your code.

## API Documentation

* [Version 0.8.1](API-documentation-0.8.1)
* [Version 0.8.0](API-documentation-0.8.0)
* [Version 0.7.0](API-documentation-0.7.0)
* [Version 0.6.0](API-documentation-0.6.0)
* [Version 0.5.0](API-documentation-0.5.0)
* [Version 0.4.0](API-documentation-0.4.0)
* [Version 0.3.0](API-documentation-0.3.0)
* [Version 0.2.0](API-documentation-0.2.0)
* [Version 0.1.0](API-documentation-0.1.0)
