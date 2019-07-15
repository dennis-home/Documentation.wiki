#### **For the client, a WCF(SOAP) service's exposed interface is always synchronous!**

> *What? Are you sure? Whenever I make my service call async by returning a Task and name it Async, it will be exposed when the service proxy is created.* 

Well I can tell you it is not. Whenever a service is started it is smart enough to expose the result from your task and if needed rename you function to remove the Async addition. When creating a proxy it’s this synchronous version that will be wrapped in a Task and therefor can be used  a-synchronous with an await statement. The framework will remove the addition again and this time will call the service with the *InvokeAsync* method which allows us to wait for the result.

> *But this make no sense, does it?*

It makes perfect sense if you look at it from the client perspective who is consuming your interface. It doesn’t care about how you handle your request internally. Whether it’s handled synchronous or not, the consumer just wants the result and will have to wait for it. So by the end, it’s the client who is responsible for how it wants to handle its requests. It can do it synchronous or not depending on its need and the proxy generated is just  helping us to make that easy to do. 

> *But I reference the service interface directly in my projects and therefor make all the interfaces return a Task object making the service a-synchronous.*

No, there is no such a thing as a-synchronous WCF(SOAP) service interface. If you start your service and look at the WSDL, do you see any a- synchronous functions? Is any of them still named with the Async addition and do they return a Task object? No they don’t since the WCF service cannot be a-synchronous from a client perspective. But yes, you can still call your service with an await statement and it will do what you expect it to do, how cool is that. As I stated earlier, when wrapping your call in a task it will call your service with the *InvokeAsync*. 

> *You claim that all calls to a WCF service are synchronous, how can I call the synchronous version since I have to return a Task in my interface because of the async and await pattern.* 

You can use *Task.Run( () => client.DoMyThingAsync()).GetAwaiter().GetResult()* but this is in most cases not how you would like to solve the problem. If running in a ASP.Net or Core environment, the Task.Run will create a thread that is not optimized for use in those environments and should be avoided as much as possible plus it can cause potential deadlocks. And isn’t it weird that you try to make a synchronous call, that is made a-synchronous, synchronous again! 

> *How about the Task.FromResult to make it possible to make a a-synchronous call to an internal synchronous service call?*

This pattern or hack even, is only used to make it possible to have a Task based definition in your interface, but other than that it is doing nothing at all since the service is ignoring the task object and just returns the value set. On the client site the framework will see Task based call and do a *InvokeAsync* for you. But with both version we are forcing the client to make an a-synchronous call even when it’s not the preferred way for the client. There is no need for a single threaded application to do a-synchronous work. 

> *But what do we do then?*

Well, all you have to do is define both synchronous and a-synchronous interfaces, that’s all. Now you think that defining both signatures will force you to implement both, but that is not the case. Remember how I told that the service will strip of any Async addition and the Task, and when calling it will always call that version but on the client side, based on the signature, synchronous or a-synchronous invoke it. So let’s put it in to practice.

Let’s create a service that will return it’s version number and it read all text from a file on the server. The first method has  no need to be a-synchronous on the service, it’s simply returning a static string. The later one is using some I/O time and therefor can be made a-synchronous. So the interface and implementation would look like this.

```CSHARP
 [ServiceContract]
  public interface IMyService {
    [OperationContract]
    string GetVersion();
    [OperationContract]
    Task<string> ReadFileWithLineNumbersAsync(string fileName);
  }
 
  public class Service : IMyService {
    public string GetVersion() {
      return "1.0";
    }

    public async Task<string> ReadFileWithLineNumbersAsync(string fileName) {
      StringBuilder text = new StringBuilder();
      using (FileStream fileStream = File.OpenRead(fileName)) {
        using (TextReader textReader = new StreamReader(fileStream)) {
          string line;
          int lineNumber = 0;
          while ((line = await textReader.ReadLineAsync()) != null) {
            text.AppendLine($"{++lineNumber} : {line}");
          }
        }
      }
      return text.ToString();
    }
  }
```

Now we are going to run our service an have a look at the WSDL it generates for use. Down here you can see the stripped down version of the whole file.

```XML
<wsdl:portType name="IService">
	<wsdl:operation name="GetVersion"></wsdl:operation>
	<wsdl:operation name="ReadFileWithLineNumbers"></wsdl:operation>
</wsdl:portType>
```

Do you notice that we do not have a function *ReadFileAsync* anymore! Like magic the framework removed the Async addition and is returning a string not a Task. Therefor making the call synchronous. It's up to the client to make the call to the service a-synchronous or not. 

Let's make a small console application consuming our service by using the interface *IService*. 

```csharp
  static async Task Main(string[] args) {
    Client<IMyService> client = new Client<IMyService>();

    string version = client.Channel.GetVersion();
    Console.WriteLine($"You are running version {version}");

    string text = await client.Channel.ReadFileWithLineNumbersAsync("c:\\example.txt");
    Console.WriteLine(text);
  }
```

Now I'm forced to use the *ReadFileAsync* with an await and make the Main function async, but we are on a single thread and there is no need for all the overhead of making the call a-synchronous for me. It can even be the case that it is almost impossible to make the call a-synchronous and that's where we start to implement the Task.Run construction. 

> *Come on.... Now give me the solution!*

Just bare with me a little bit longer. 

Calling a WCF service is making a call, most of the time over http, to a named service. The url created is based on the name of the interface and the function called stripped of the Async addition. The solution will be to create an interface with both versions, so a Sync and Async version in the interface. But if we do that we have to implement both versions on the service as well since the interface is forcing us to do so. 

On the client side, the interface is only used to define the name and signature, so we are simply creating a second interface without any implementation and define both versions. 

```csharp
  [ServiceContract]
  // Inherit from this interface in your service-implementation (MyService.svc)
  public interface IMyService {
    [OperationContract]
    string GetVersion();
    [OperationContract]
    Task<string> ReadFileWithLineNumbersAsync(string fileName);
  }

  [ServiceContract(Name = "IMyService")]
  // Use this interface to instantiate your client (var client = new Independer.ServiceModel.Client<IMyServiceContract>() )
  public interface IMyServiceContract
  {
    [OperationContract]
    string GetVersion();
    [OperationContract]
    Task<string>  GetVersionAsync();

    [OperationContract]
    string ReadFileWithLineNumbers(string fileName);
    [OperationContract]
    Task<string> ReadFileWithLineNumbersAsync(string fileName);
  }
```

We do not have to make any changes to the implementation, but take a good look at the *ServiceContract* attribute above the new interface. We give it the name of the implemented service and use the correct naming convention. 

Look at our implementation on the client's Main function.

```csharp
   static void Main(string[] args) {
      Client<IMyServiceContract> client = new Client<IMyServiceContract>();

      string version = client.Channel.GetVersion();
      Console.WriteLine($"You are running version {version}");

      string text = client.Channel.ReadFileWithLineNumbers("c:\\example.txt");
      Console.WriteLine(text);
    }
```

By implementing the second interface *IMyServiceContract* we have the choice to determine which way we would like to call the service. 

> And that is all?

Yes, it's really that simple but I would like a add a note. 

- Whenever you feel the need in a ASP.NET or Core application to use a Task.Run you should really scratch behind one's ear if its really needed. As stated before, the thread pool is not optimized to use a thread created by this function and therefor should be avoided at any cost. 
- Think before you try and make the whole world a-synchronous since it does come with a cost and is often not needed and can even decrease the performance where you would expect the opposite. 



