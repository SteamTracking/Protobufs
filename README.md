# Steam and Valve game protobufs

Protobufs of Steam and Valve's games. This repository syncs them from [SteamTracking](https://github.com/SteamTracking/SteamTracking) and the GameTracking repositories after each update. The `csgo` folder holds Counter-Strike 2.

[SteamKit's protobuf dumper](https://github.com/SteamRE/SteamKit/tree/master/Resources/ProtobufDumper) dumps the protobufs from binaries.

Each folder has the `google/protobuf/descriptor.proto` of its binaries, because game binaries add options such as `boxed_type`. Compile with that folder as the import path:

```sh
protoc -I csgo csgo/usermessages.proto
```

A [separate dumper](https://github.com/SteamTracking/SteamTracking/blob/master/tools/dump_javascript_protobufs.ts) reads the `webui` protobufs from Steam's minified JavaScript. These dumps lack some information that binary dumps have.

> [!NOTE]
> Artifact and Underlords protobufs are no longer updated automatically.
