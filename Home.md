# Installation
Use the Marketplace Client to install.

# Usage
1. On the Catalog Item, goto to Related Lists "Variable Sets" > "Edit ..." and add the "MRVS Observer"
2. Create a new onLoad Client Script for the Catalog Item that should detect the MRVS changes:
```javascript
function onLoad() {
  updateVariableState();
  CustomEvent.on('scp_mrvs_changed', function (mrvsName, operation) {
    if (mrvsName == 'MY_MRVS_NAME') {
      updateVariableState();
    }
  });

  function updateVariableState() {
    var mrvs = JSON.parse(g_form.getValue('MY_MRVS_NAME') || '[]');
    if (mrvs.length > 0) {
      g_form.setReadOnly('CAT_ITEM_VARIABLE', true);
    } else {
      g_form.setReadOnly('CAT_ITEM_VARIABLE', false);
    }
  }
}
```
Note: The operation is either create, delete or update.

# Uninstall
Open the Application using the Application Picker and hit Delete