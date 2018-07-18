To create a new model, first import `Model` on your project.

```import { Model } from "react-native-orm";```

Set the model's properties using `this.modelName` and `this.fields`.

`this.modelName = 'User';`

`this.fields = { id: 'string|primary', name: 'string' };`

Set the database table for the model

`this.tableName(this.modelName)`

`     .tableFields(this.fields);`