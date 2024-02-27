### ¿Qué es el testing?
* el testing gestiona el riesgo que puede ocurrir

***
### tipos de testing
1. Static analysis : corre en mi editor. encuentra typos, llama a funciones incorrectas y autocompleta el codigo(TS es un statis analaizer y eslint igual)
2. unit test: este tarda mas en realizarse, este verifica que mi codigo funcione como deberia
3. pruebas de integracion: valida que el sistema funcione bien, minetras que unit test vaida que una parte funcione bien del sistema
4. Revision de codigo
5. QA: prueba manuales y funcionales

### La piramdie del testing
![image](https://github.com/xXMolinaXx/typescript/assets/42689547/761dd18f-bf83-4bf0-8c39-927ff0626930)
![image](https://github.com/xXMolinaXx/typescript/assets/42689547/a655d94b-b359-4a0b-bc5d-b057a1f38af3)
- unit test: son prueba al codigo que prueba una unidad de codigo
- integration test: ya no probamos una sola unidad , si no dos o mas unidades de forma integrada
- end to end test: ahora se hacen pruebas a nuestras unidades usando  sistemas de terceros
- UI test: se hacen pruebas al UI, son pruebas mas manuales

### Deuda tecnica
La deuda técnica es el costo del trabajo adicional causado por la elección de la solución más rápida en lugar de la más efectiva. Si bien, en ocasiones, la deuda técnica vale la pena, es importante que tu equipo comprenda las ventajas y las desventajas de las decisiones apresuradas y cómo gestionar el retrabajo de una manera eficiente. En este artículo, explicamos qué es la deuda técnica, compartimos técnicas para evitarla y echamos un vistazo a cómo diferenciar entre las decisiones valiosas y las que no lo son
 
![image](https://github.com/xXMolinaXx/typescript/assets/42689547/614b6793-4c05-4b9d-8147-8a91b5b1c5bc)
piramide de trofeo

### Metodologias
* TDD (Test Driven Development): Desarrollo guiado por pruebas, donde primero se hacen las pruebas antes de escribir el código (primero los expects).
* BDD (Behavior Driven Development): Desarrollo guiado por comportamiento de acuerdo a los requisitos y luego las pruebas.
* AAA : "Mantra" para hacer pruebas _____ preparar Arrange | Given dado algo _________ ejecutar Act | When cuando resolver hipótesis Assert | Then entonces

otros:
* concepto Falso Positívo Cuando una prueba indica un error, pero todo está bien, por ejemplo, testeando el método suma de 1 +1 y pongo el expect en 5, es un falso positivo, luego la prueba está mal.

* Falso Negativo Son más comunes, ya que parece que todo está normal, pero no se ha identificado el error, el set de pruebas debería ser más amplio; esto sucede cuando caemos en tan solo, probar el Happy Path, probar las condiciones en las que sabemos que el sistema funciona, por ejemplo, en el SUT de dividir las primeras pruebas salían bien porque no se tomó en cuenta la división entre cero 0, luego se hizo la prueba y el refactor. En caso de falso negativo lo mejor es aplicar TDD.

* Sistema Legacy Son sistemas que te piden agregar pruebas a algo funcional, incluso en paralelo; hay que refactorizar los métodos enormes a pequeños para hacer unit test de pocos a muchos métodos; legacy no lleva una buena arquitectura.

* Clean Architecture Este patrón lleva buenas prácticas desde el principio, cada método está bien dividido y con responsabilidades acertadas, es mucho más facil de agregar el set de pruebas.

Jest node js 
* reporte de covertura: npm run test -- --coverage , crea una carpeta coverage donde se guarda un archivo hmtl con u reporte mostrandome todos las pruebas realizadas
* doubles (mocking): sirven para simular atributos metodos etc
Dummy: Son datos ficticios para llenar información.
Fake: Son objetos que simulan comportamientos o datos; como un usuario ficticio.
Stubs: Son proveedores o APIs de tatos preparados (BD Clima).
Spies: Son como los stubs, pero se dejan espiar su comportamiento, comunicación e invocación.
Mocks: Stubs + Spies, pueden estar pre-programados para enviar las respuestas supuestas.
