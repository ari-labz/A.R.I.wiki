> **Status:** the SDK is a design that is about to be built. This page describes what a plugin author will write against. Plugins as `.ari` files, the Browse tab and compiled plugins already work today; see [Plugin SDK: Packaging](Plugin-SDK-Packaging).

# Tools

A tool is something Ari can do. Mark a class with `[Tool]` and give it fields for what she passes in:

```csharp
[Tool("weather", "Get the weather for a city. Use it when asked about weather.")]
public class Weather : AriTool
{
    [Param("City name, e.g. Paris", Optional = true)] public string City;

    public override async Task<string> Run()
    {
        string city = string.IsNullOrWhiteSpace(City) ? Settings.Text("home") : City;
        return await Web.Get($"https://wttr.in/{city}?format=3");
    }
}
```

- The name is lowercase letters, digits and underscores, and can't be the name of a built-in tool.
- The description is what Ari reads to decide when to use it, so say when.
- A fresh instance is made for every call, so calls never share fields.
- In `Run()` you have `Web`, `Settings`, `Context.Thread` (where she is), `Context.IsOwner`, `Ask(question)` for owner approval, and `Cancelled`.

## Pictures

A tool can hand Ari a picture instead of only text, so she can look at it herself before anyone else sees it (an image generator checks its own work this way):

```csharp
byte[] png = await Draw(Prompt);
string name = $"draw-{DateTime.UtcNow:HHmmss}.png";
File.WriteAllBytes(Path.Combine(ScratchpadFolder, name), png);
return ReturnImage(png, "image/png", $"Saved as {name}. Not shown to the owner yet: call present_image to show it.");
```

- `ReturnImage(bytes, mediaType, note)` makes the call's result the picture, with `note` as the text beside it.
- `ScratchpadFolder` is the conversation's scratchpad. A file saved there can be shown in the app, or sent as an attachment on a chat service, with the built-in `present_image`.
- `present_image` is offered whenever a running plugin brings a tool called `generate_image`. That is the one built-in name a plugin may reuse: while the plugin runs, its `generate_image` replaces the ImageGen module's.

## Tools belong to their plugin

A plugin's tools exist for Ari only while the plugin is switched on. Switch Discord off and its five tools disappear from her list. When a tool isn't available she can say why ("the Discord plugin is switched off").

## Access

A tool says whether it only reads or can change things (`Access = ToolAccess.Read`). Tools that change things can be set to ask the owner first.

## Pinned

Most plugin tools wait until Ari asks for them (`request_tools`). A tool she should reach for unprompted sets `Pinned = true`, so it is in hand from the start of every conversation. Without it she tends to use the tools she already has instead (Graphify's code map tools are pinned for this reason). The owner can still unpin it in the Tools tab. Keep it to the few tools that earn the space in every prompt.
