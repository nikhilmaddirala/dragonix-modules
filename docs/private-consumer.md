# Private Dragonix consumer contract

The private Dragonix flake pins this repository as a GitHub input. Import
`homeManagerModules.core` alongside the consumer's own modules:

```nix
inputs.dragonix-public.url = "github:nikhilmaddirala/dragonix-modules";

homeManagerModules = [
  inputs.dragonix-public.homeManagerModules.core
  ./private-modules.nix
];
```

The public module owns only sanitized, opt-in options under
`dragonix.public.features`. Private host composition, secrets, host-specific
paths, and runtime topology remain in the private consumer.
