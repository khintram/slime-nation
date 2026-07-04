# SlimeNation Resource Packs

`slime-nation-sonar.zip` is the first custom visual pack for the Sight system.

It overrides vanilla particle definitions used by the sonar renderer so the plugin can keep
spawning known vanilla particles while the client renders them with SlimeNation-specific
sonar sprites.

Current target:

- Current plugin renderer: `Particle.ELECTRIC_SPARK`
- Custom sprite: `assets/slimenation/textures/particle/sonar/sonar_dot.png`
- Overrides included for `dust`, `glow`, and `electric_spark` so the renderer can switch
  between them during playtest without rebuilding the pack.

Built ZIP:

- `resourcepacks/slime-nation-sonar.zip`
- SHA-1: `2a669586089ac6ddf0779a112faa2b1a82b1659d`

Delivery note: Minecraft server resource packs require an HTTP(S) URL reachable by the
client. Until we add hosting, install the ZIP manually on the client for visual testing.
