Vital uses commonly used spring syntax and conventions, so for data management in Vital, you would use `VitalRepository<T, ID>` and `VitalEntity<T>` classes, combined with Service classes, that encapsulate business logic.  
Heres an example:
```kotlin
class Home : VitalEntity<UUID> {
    // ...
}

@Repository
class HomeRepository : VitalRepository<Home, UUID> {
    // ...
}

@Service
class HomeService {
    // ...
}
```