# WebSockets & gRPC

> Real-time and high-performance RPC — two powerful communication alternatives to REST.

## WebSockets

```go
package main

import (
    "log"
    "net/http"
    "github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
    CheckOrigin: func(r *http.Request) bool {
        return true // allow all origins in dev; restrict in prod
    },
}

type Message struct {
    Type    string `json:"type"`
    Content string `json:"content"`
}

func wsHandler(w http.ResponseWriter, r *http.Request) {
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Printf("upgrade error: %v", err)
        return
    }
    defer conn.Close()

    // Set limits
    conn.SetReadLimit(512 * 1024) // 512KB max message

    for {
        var msg Message
        if err := conn.ReadJSON(&msg); err != nil {
            if websocket.IsUnexpectedCloseError(err,
                websocket.CloseGoingAway, websocket.CloseNormalClosure) {
                log.Printf("read error: %v", err)
            }
            break
        }

        // Echo back
        if err := conn.WriteJSON(Message{
            Type:    "echo",
            Content: "got: " + msg.Content,
        }); err != nil {
            log.Printf("write error: %v", err)
            break
        }
    }
}

// Broadcast hub
type Hub struct {
    clients   map[*websocket.Conn]bool
    broadcast chan []byte
    mu        sync.RWMutex
}

func (h *Hub) run() {
    for msg := range h.broadcast {
        h.mu.RLock()
        for client := range h.clients {
            client.WriteMessage(websocket.TextMessage, msg)
        }
        h.mu.RUnlock()
    }
}
```

## gRPC

**proto file (user.proto):**
```protobuf
syntax = "proto3";
package user;
option go_package = "github.com/myorg/myapp/pb";

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc CreateUser(CreateUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (stream User); // server streaming
}

message User {
    int32 id = 1;
    string name = 2;
    string email = 3;
}

message GetUserRequest { int32 id = 1; }
message CreateUserRequest { string name = 1; string email = 2; }
message ListUsersRequest {}
```

```bash
protoc --go_out=. --go-grpc_out=. user.proto
```

**gRPC server:**
```go
import (
    "google.golang.org/grpc"
    pb "github.com/myorg/myapp/pb"
)

type userServer struct {
    pb.UnimplementedUserServiceServer
}

func (s *userServer) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    // fetch from DB
    return &pb.User{Id: req.Id, Name: "Alice", Email: "alice@example.com"}, nil
}

func (s *userServer) ListUsers(req *pb.ListUsersRequest, stream pb.UserService_ListUsersServer) error {
    users := []pb.User{{Id: 1, Name: "Alice"}, {Id: 2, Name: "Bob"}}
    for _, u := range users {
        u := u
        if err := stream.Send(&u); err != nil {
            return err
        }
    }
    return nil
}

func main() {
    lis, _ := net.Listen("tcp", ":9090")
    srv := grpc.NewServer(
        grpc.UnaryInterceptor(loggingInterceptor),
    )
    pb.RegisterUserServiceServer(srv, &userServer{})
    srv.Serve(lis)
}

func loggingInterceptor(ctx context.Context, req any,
    info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
    start := time.Now()
    resp, err := handler(ctx, req)
    log.Printf("%s took %v err=%v", info.FullMethod, time.Since(start), err)
    return resp, err
}
```

**gRPC client:**
```go
conn, _ := grpc.Dial("localhost:9090", grpc.WithTransportCredentials(insecure.NewCredentials()))
defer conn.Close()

client := pb.NewUserServiceClient(conn)

ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

user, err := client.GetUser(ctx, &pb.GetUserRequest{Id: 1})
fmt.Println(user.Name, err)

// Streaming
stream, _ := client.ListUsers(ctx, &pb.ListUsersRequest{})
for {
    user, err := stream.Recv()
    if err == io.EOF { break }
    if err != nil { log.Fatal(err) }
    fmt.Println(user.Name)
}
```

## Interview Questions

1. **When would you use WebSockets vs REST?**
   → WebSockets for real-time bidirectional communication (chat, live dashboard, gaming). REST for request-response where the client initiates all communication. WebSockets maintain a persistent connection; REST is stateless.

2. **What are the advantages of gRPC over REST?**
   → Protocol Buffers (binary, smaller payload, typed schema). HTTP/2 multiplexing (multiple streams on one connection). Strong typing via generated code. Bi-directional streaming. Better for internal microservice communication.

3. **What is server-side streaming in gRPC?**
   → The client sends one request and the server responds with a stream of messages. Useful for large datasets or live updates. The client reads via `stream.Recv()` in a loop until `io.EOF`.
