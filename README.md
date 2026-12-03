# Steam and Valve game protobufs

Protobufs of Steam and Valve's games, dumped automatically as updates arrive in [SteamTracking](https://github.com/SteamTracking/SteamTracking) and its GameTracking repositories. The `csgo` folder holds Counter-Strike 2.

Protobufs from binaries are dumped with [SteamKit's protobuf dumper](https://github.com/SteamRE/SteamKit/tree/master/Resources/ProtobufDumper).

Each folder has the `google/protobuf/descriptor.proto` of its binaries, because game binaries add options such as `boxed_type`. Compile with that folder as the import path:

```sh
protoc -I csgo csgo/usermessages.proto
```

The `webui` folder is dumped from Steam's minified JavaScript by a [separate dumper](https://github.com/SteamTracking/SteamTracking/blob/master/tools/dump_javascript_protobufs.ts), so it lacks some information that binary dumps have.

> [!NOTE]
> Artifact and Underlords protobufs are no longer updated automatically.
