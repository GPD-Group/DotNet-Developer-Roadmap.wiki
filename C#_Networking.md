Networking is an integral part of any host-based communication that takes place during development. One common usage of networking in programming is accessing the database a program might use remotely or on the local network.

Host based network communication involves using the host's IP address (ipv6 or ipv4) and a chosen port number to create a socket. This socket is used to communicate application data between hosts via packets. While this is greatly beneficial for programs to use, it can become a huge security risk if the application is not secured properly.

Here is an example of using networking in C#:

```cs
IPEndPoint ipEndPoint = new(ipAddress, 11_000);

using Socket client = new(
    ipEndPoint.AddressFamily, 
    SocketType.Stream, 
    ProtocolType.Tcp);

await client.ConnectAsync(ipEndPoint); //This line of code asychronously connects to an ip address
while (true)
{
    // Send message.
    var message = "Hi friends 👋!<|EOM|>"; //EOM is used to indicate the end of the message so the string stops being read
    var messageBytes = Encoding.UTF8.GetBytes(message); //This converts the message into bytes so it can be sent over the network
    _ = await client.SendAsync(messageBytes, SocketFlags.None);
    Console.WriteLine($"Socket client sent message: \"{message}\"");

    // Receive ack.
    var buffer = new byte[1_024];
    var received = await client.ReceiveAsync(buffer, SocketFlags.None);
    var response = Encoding.UTF8.GetString(buffer, 0, received);
    if (response == "<|ACK|>")
    {
        Console.WriteLine(
            $"Socket client received acknowledgment: \"{response}\"");
        break;
    }
    // Sample output:
    //     Socket client sent message: "Hi friends 👋!<|EOM|>"
    //     Socket client received acknowledgment: "<|ACK|>"
}

client.Shutdown(SocketShutdown.Both);
```

In the above example, the code is sending a message back and forth between two different clients. It is using the TCP protocol, but there are others that can be used as well. When it comes to simply transferring information, TCP and UDP are the main protocols used. 

TCP is useful for making sure the whole message/transfer gets through. It does this by using sending SYN and ACK packets in the process called a "handshake" between two clients. Once it is confirmed that both clients have a good connection, data transfer begins.

UDP is useful for sending data fast without ensuring all of it is received. Rather than establishing a confirmed connection using a handshake, UDP will start immediately firing data towards the host that requested from it without confirming there is a solid connection. This means not all the data will necessarily get through. 