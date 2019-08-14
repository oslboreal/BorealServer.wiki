`        static void Main(string[] args)`
        `{`
            `Server.receivedRequestEvent += ProcessRequest;`
            `Server.Instance.Start();`
        `}`

        `private static void ProcessRequest(Socket handler, string request)`
        `{`
            `Console.WriteLine(request);`
            `Server.Send(handler, "This is a response to client!!");`
            `Server.Close(handler);`
        `}`
    `}`