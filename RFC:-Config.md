My idea for the config is as follows:

* _everything_ that's configurable goes in the config.
* All plugins expose their configuration through the config
* Enabling plugins can be done through the config and the module-manager (tbd)


## Examples

```js
import {apiConfig} from './api';
{
  plugins: ['aurelia-api', 'aurelia-orm', 'aurelia-authentication'],
  api: apiConfig
}
```