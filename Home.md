# Funciones avanzadas

## Capturar trafico de red

Para capturar el trafico de red debemos configurar la capability `"goog:loggingPrefs"  {"performance": "ALL"}` en el archivo `serenity.conf`

Una vez realizada esta configuración podremos capturar todo el trafico como se muestra a continuación:

```java
List<LogEntry> entries = getDriver().manage().logs().get(LogType.PERFORMANCE).getAll();
System.out.println(entries.size() + " " + LogType.PERFORMANCE + " log entries found");
```
Si queremos visualizar todos los registros podemos ejecutar lo siguiente:

```java
for (LogEntry entry : entries) {
    System.out.println(new Date(entry.getTimestamp()) + " " + entry.getLevel() + " " + entry.getMessage());
}
```

