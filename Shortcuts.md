## Setvariable
You can write a setvariable mechanic by writing a string of text following the pattern `[scope].[name]=` or `[scope].[type].[name]=`
- scope can be
  - c for caster
  - t for target
  - w for world
  - g for global
  - s for skill
- type can be
  - i for Integer (if no .[type] is used, this is the default)
  - f for Float
  - d for Double
  - s for String
- name is the name of the variable