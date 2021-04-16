Generar directorio dist a partir de src con:
```
cd 
yarn install
yarn global add gulp
gulp build sass build-js build-html imgmin
```

Las reglas de la generación se especifican en `gulpfile.js`.

En una aplicación rails, si se usa sprockets dist será como public y src sería app/assets (más algunos archivos que se copien de node_modules). 

Se propone transformar las 6 reglas, usando sprockets

build:


