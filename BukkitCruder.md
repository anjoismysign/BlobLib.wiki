Here is an example of usage.

The identification will always be the UUID#toString of the Player.

```java
package io.github.anjoismysign.example;

import io.github.anjoismysign.bloblib.managers.cruder.BukkitCruder;
import io.github.anjoismysign.bloblib.managers.cruder.BukkitCruderBuilder;
import io.github.anjoismysign.psa.crud.Crudable;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.time.Instant;
import java.util.Optional;
import java.util.UUID;

/**
 * An example plugin demonstrating the use of BukkitCruder to manage 
 * persistent player data using the Person class.
 */
public class PersonPlugin extends JavaPlugin {

    private BukkitCruder<Person> personCruder;

    @Override
    public void onEnable() {
        this.personCruder = new BukkitCruderBuilder<Person>()
                .plugin(this)
                .crudableClass(Person.class)
                //If not provided the createFunction, it uses the public constructor with a String parameter
                //.createFunction(Person::new)
                .build();
    }

    @Override
    public void onDisable() {
        if (personCruder != null) {
            personCruder.saveAll();
        }
    }

    /**
     * Retrieves the Person data object associated with a specific Player if it is cached.
     *
     * @param player The player to look for.
     * @return An Optional containing the Person object, or empty if not found.
     */
    public Optional<Person> getPerson(Player player) {
        return personCruder.isCrudable(player);
    }

    /**
     * Represents a persistent data model for a Person.
     * This class is compatible with BukkitCruder for automatic JSON persistence.
     */
    public static class Person implements Crudable {
        private final String identification;
        private final long dateOfBirthEpochMilli;
        private boolean isMale = true;

        /**
         * Constructs a new Person. 
         * The date of birth is set to the current system time and cannot be changed.
         *
         * @param identification The unique identifier (usually a Player UUID string).
         */
        public Person(String identification) {
            this.identification = identification;
            this.dateOfBirthEpochMilli = Instant.now().toEpochMilli();
        }

        /**
         * Gets the unique identification of this person.
         *
         * @return The identification string.
         */
        @Override
        @NotNull
        public String getIdentification() {
            return this.identification;
        }

        /**
         * Checks if the person is male.
         *
         * @return true if male, false otherwise.
         */
        public boolean isMale() {
            return isMale;
        }

        /**
         * Sets the gender status of the person.
         *
         * @param male true for male, false for female.
         */
        public void setMale(boolean male) {
            this.isMale = male;
        }

        /**
         * Gets the date of birth in milliseconds since the Unix epoch.
         * This value is immutable once the object is created.
         *
         * @return The epoch milli timestamp.
         */
        public long getDateOfBirthEpochMilli() {
            return dateOfBirthEpochMilli;
        }

        /**
         * Retrieves the online Bukkit Player associated with this Person's identification.
         *
         * @return The Player object if online, or null if the player is offline.
         */
        @Nullable
        public Player getPlayer() {
            try {
                return Bukkit.getPlayer(UUID.fromString(this.identification));
            } catch (IllegalArgumentException e) {
                return null;
            }
        }
    }
}
```