CustomEntityAPI provides a simple and version-independant way to create your custom entities.

# NMS Entity class
You firstly need to create your custom entity class. This is the class instanciated when spawning your entity. It manage attributes and behavior of your entity.

Begin by extend from the desired entity:
```java
public class CustomZombie extends EntityZombie { //net.minecraft.server.v1_x_Rx.EntityZombie

}
```

## Constructor and persistency

### Before 1.14
In 1.13.x versions, you need to create a constructor asking for a `net.minecraft.server.v1_x_Rx.World`.
```java
public class CustomZombie extends EntityZombie {
  
    public CustomZombie(World world) {
      super(world);
    }
}
```

Before making the entity persistent, you need to get the corresponding custom NMS `EntityTypes`. You can use the `PersistentEntity` interface to get, then store your custom type.
```java
public class CustomZombie extends EntityZombie implements PersistentEntity {
  
    private CustomEntityRoot<? extends Entity> type;

    public CustomZombie(World world) {
      super(world);
    }

        @Override
    public void setCustomType(CustomEntityRoot<? extends Entity> type) {
        this.type = type;
    }

    @Override
    public EntityTypes<?> P() {
        return (EntityTypes<?>) type.getHandle();
    }
}
```

You can now override the `P` method, replacing the vanilla `EntityTypes` by your custom one.
```java
public class CustomZombie extends EntityZombie implements PersistentEntity {
  
    private EntityTypes<CustomZombie> nmsType;

    public CustomZombie(World world) {
      super(world);
    }

        @Override
    public void setCustomType(CustomEntityRoot<? extends Entity> type) {
        this.type = type;
    }

    @Override
    public EntityTypes<?> P() {
        return (EntityTypes<?>) type.getHandle();
    }
}
```

### Since 1.14
The default NMS entity constructor changed since 1.14, requiring a NMS World and the NMS type used to spawn the Entity. Let's override it.
```java
public class CustomZombie extends EntityZombie {

    private EntityTypes<? extends EntityZombie> customNMSType;

    public CustomZombie(EntityTypes<? extends EntityZombie> entityTypes, World world) {
        super(EntityTypes.ZOMBIE, world); //Don't pass your custom type here. Attributes values are hardcoded and will produce an NPE if you pass an unrecognized type.
        this.customNMSType = entityTypes;
    }
}
```

While saving entity, the server gets the `EntityTypes` to save using the `getEntityTypes` method. You must override it to make your entity restart-persistent.

**Note: Before 1.15, this method is called `C`.**
```java
public class CustomZombie extends EntityZombie {

    private EntityTypes<? extends EntityZombie> customNMSType;

    public CustomZombie(EntityTypes<? extends EntityZombie> entityTypes, World world) {
        super(EntityTypes.ZOMBIE, world);
        this.customNMSType = entityTypes;
    }

    @Override
    public EntityTypes<?> getEntityType() { //This method is named `C` in 1.14.x
        return type;
    }
}
```


# Creating your CustomEntityRoot
A `CustomEntityRoot` is the main part of your `CustomEntityType`. It extends from `CustomEntityType` and provides extra attributes like your custom mob's  String id.

## NMS composite root
You actually have to make an implementation of your entity for each versions. CustomEntityAPI provides an elegant way to manage your implementation: the `CompositeEntityRoot` class.

Let's extend from this class and implement required methods:
```java
public class CustomZombieRoot extends CustomEntityRoot<Zombie> {

    @Override
    public String getBaseKey() {
        return "zombie";
    }

    @Override
    public String getKey() {
        return "custom_zombie";
    }

    @Override
    public CreatureType getCreatureType() {
        return CreatureType.MONSTER;
    }
}
```
**Note: You can also override CustomEntityType's methods if they're implementation-independants.**


#### Registering implementations
After setting up your CustomEntityRoot, you need to register your NMS implementations by using `CompositeEntityType#setVersion(ServerVersion, Supplier<CustomEntityType<T>>)'.

```java
public class CustomZombieRoot extends CustomEntityRoot<Zombie> {

    {
        setVersion(ServerVersion.v1_13, io.github.iltotore.customentity.v1_13_R1.example.CustomZombieType::new);
        setVersion(ServerVersion.v1_13_2, io.github.iltotore.customentity.v1_13_R2.example.CustomZombieType::new);
        setVersion(ServerVersion.v1_14, io.github.iltotore.customentity.v1_14_R1.example.CustomZombieType::new);
        setVersion(ServerVersion.v1_15, io.github.iltotore.customentity.v1_15_R1.example.CustomZombieType::new);
        setVersion(ServerVersion.v1_16_1, io.github.iltotore.customentity.v1_16_R1.example.CustomZombieType::new);
    }

    @Override
    public String getBaseKey() {
        return "zombie";
    }

    @Override
    public String getKey() {
        return "custom_zombie";
    }

    @Override
    public CreatureType getCreatureType() {
        return CreatureType.MONSTER;
    }

}
```

# Final step: Registering your Entity.
You now need to register your CustomEntityRoot using `CustomRegistry#register`.

Get the `CustomRegistry` using `NMSHandler#getRegistry`:
```java
CustomRegistry registry = CustomEntityAPI.getAPI().getRegistry();
```

then register your entity:
```java
registry.register(new CustomZombieRoot());
```
You can now use your own entity and spawn it using `/summon` !

**Note: Each modification made on your custom entity will require a server restart.**