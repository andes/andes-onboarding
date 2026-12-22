# MongoDB y Mongoose

## Objetivo

Comprender cómo persistir información en documentos y acceder a ella desde una API.

## Conceptos

MongoDB organiza documentos BSON en colecciones dentro de bases de datos. Un documento puede contener campos, objetos y arrays. Mongoose es una biblioteca de Node.js que permite definir esquemas, modelos, validaciones y consultas. No reemplaza al servidor MongoDB.

Un esquema describe los campos y reglas de los documentos; un modelo permite consultar y modificar la colección. La interfaz TypeScript y el esquema cumplen funciones distintas: una describe tipos durante el desarrollo y el otro aplica reglas en ejecución.

## Conexión

```typescript
import * as mongoose from 'mongoose';

async function conectar() {
    await mongoose.connect('mongodb://127.0.0.1:27182/heroes_training', {
        useNewUrlParser: true,
        useUnifiedTopology: true
    });
}
```

Iniciá el servidor HTTP después de conectar correctamente. Si falla la conexión, informá el error y no anuncies que la API está lista. La [guía del entorno](entorno.md#mongodb-local) prepara una instancia local aislada. Usá la importación `import * as mongoose` con la configuración validada; `esModuleInterop` no forma parte de este proyecto.

## Esquemas y consultas

Ejemplo independiente, con datos ficticios:

```typescript
import * as mongoose from 'mongoose';

interface Categoria extends mongoose.Document {
    nombre: string;
}
const schema = new mongoose.Schema({
    nombre: { type: String, required: true, trim: true }
});
const CategoriaModel = mongoose.model<Categoria>('Categoria', schema);

async function buscarCategorias() {
    return CategoriaModel.find({}).sort({ nombre: 1 }).exec();
}
```

Operaciones habituales: `find`, `findById`, `create`, `findByIdAndUpdate` y `findByIdAndDelete`. Las consultas pueden ejecutarse con `.exec()` y esperarse mediante `await`. En actualizaciones con `findByIdAndUpdate`, utilizá `runValidators: true` para activar validadores y `new: true` si necesitás devolver el documento actualizado. Validá igualmente la entrada HTTP.

## Identificadores

MongoDB genera normalmente `_id` de tipo ObjectId. En JSON se representa como texto. No confundas ese identificador con el número utilizado en el Tour of Heroes original. Al pasar de memoria a persistencia, el [contrato HTTP](api-rest.md#metodos-y-respuestas) conservará `id` como campo público, pero su valor será un string derivado de `_id`. Adaptá los tipos y comparaciones del cliente; no mantengas dos identificadores independientes.

Validá que el parámetro recibido tenga exactamente 24 caracteres hexadecimales antes de consultar por ObjectId. En esta versión de Mongoose, `mongoose.Types.ObjectId.isValid()` también acepta ciertas cadenas de 12 caracteres; por sí solo no comprueba el formato elegido para la API. Un identificador bien formado puede no existir: distinguí 400 de 404.

Para buscar por nombre, tratá la entrada como texto literal: si usás expresiones regulares, escapá sus caracteres especiales y limitá la longitud de entrada. No pases objetos de consulta recibidos directamente a Mongoose.

Cuando pases a MongoDB, repetí las pruebas del [CRUD en memoria](tour-of-heroes-full-stack.md#etapa-2-crud-en-memoria) y comprobá además la persistencia al reiniciar.

## Aplicación en ANDES

La API utiliza Mongoose, esquemas con reglas de validación y operaciones asíncronas. En este ejercicio basta una conexión y un modelo de héroe. No uses bases ni datos reales.

## Ejercicio opcional

Creá una colección ficticia, insertá un documento, consultalo y verificá qué ocurre al omitir un campo requerido. Reiniciá el servidor y comprobá que el documento permanece.

## Conocimientos esperados

Distinguir esquema, modelo, colección y documento; ejecutar consultas; validar identificadores y comprender la persistencia.
