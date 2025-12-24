# Rodas\Dotenvx library usage

[Library files and description](library.md)

## Example

```mermaid
stateDiagram-v2
    state "Create decrypt middleware" as createMiddleware
    state "Add middleware" as addMiddleware
    state "Load data" as load
    state "Get or use values" as use 
    [*] --> createMiddleware
    createMiddleware --> addMiddleware
    addMiddleware --> load
    load --> use
    use --> [*]
```

```php
// Decryptor signature
function decrypt(string $publicKey, array $encryptedValues): array;

// Load using decryptor middleware
$arrayAdapter       = new ArrayAdapter();
$repository         = RepositoryBuilder::createWithNoAdapters()
    ->addAdapter($arrayAdapter)
    ->make();
$middleware         = new DecryptorMiddleware('decrypt');

Dotenvx::create($repository, __DIR__)
    ->addMiddleware($middleware)
    ->load();

// Get or use values
$options            = $arrayAdapter->values;
```

