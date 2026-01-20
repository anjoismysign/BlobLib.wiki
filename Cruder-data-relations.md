Here is an example of usage.

```java
package io.github.anjoismysign.example;

import io.github.anjoismysign.bloblib.managers.cruder.BukkitCruder;
import io.github.anjoismysign.bloblib.managers.cruder.BukkitCruderBuilder;
import io.github.anjoismysign.bloblib.managers.cruder.Cruder;
import io.github.anjoismysign.psa.PostLoadable;
import io.github.anjoismysign.psa.crud.Crudable;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import org.jetbrains.annotations.NotNull;

import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.Random;
import java.util.UUID;

/**
 * Plugin demonstrating complex data relations using BukkitCruder and Cruder.
 */
public class AccountPlugin extends JavaPlugin {

    private BukkitCruder<Account> accountCruder;
    private Cruder<PersonProfile> profileCruder;

    private static final String[] FRUITS = {
            "Apple", "Banana", "Cherry", "Grape", "Kiwi", "Lemon", "Mango", "Orange",
            "Papaya","Raspberry", "Strawberry", "Watermelon", "Zucchini"
    };

    public static String randomFruitName() {
        Random random = new Random();
        int randomIndex = random.nextInt(FRUITS.length);
        return FRUITS[randomIndex];
    }

    @Override
    public void onEnable() {
        this.profileCruder = Cruder.of(this, PersonProfile.class, PersonProfile::new);
        this.accountCruder = new BukkitCruderBuilder<Account>()
                .plugin(this)
                .crudableClass(Account.class)
                .build();
    }

    @Override
    public void onDisable() {
        accountCruder.getAll().forEach(Account::save);
        if (accountCruder != null) {
            accountCruder.saveAll();
        }
    }

    /**
     * Retrieves the Account associated with a specific Player.
     *
     * @param player The player to look for.
     * @return An Optional containing the Account, or empty if not cached.
     */
    public Optional<Account> getAccount(Player player) {
        return accountCruder.isCrudable(player);
    }

    /**
     * Represents a Player Account which manages multiple profile views.
     */
    public static class Account implements Crudable, PostLoadable {
        private final String identification;
        private final List<ProfileView> profiles;
        private int currentProfileIndex;

        private transient AccountPlugin plugin;
        private transient Cruder<PersonProfile> profileCruder;
        private transient PersonProfile currentProfile;

        /**
         * Called when an Account is created (there's no Account linked to the identification).
         * @param identification The identification assigned to this Account, currently set as the Player#getUniqueId then UUID#toString
         */
        public Account(String identification) {
            this.identification = identification;
            this.profiles = new ArrayList<>();
            onPostLoad();
            createProfile();
            this.currentProfileIndex = profiles.size() - 1;
        }

        /**
         * Automatically called (by psa, the Cruder and BukkitCruder backend) when an Account already exists.
         * Not called when it is created (unless called in the createFunction, which in this case is the Account constructor)
         */
        @Override
        public void onPostLoad() {
            this.plugin = JavaPlugin.getPlugin(AccountPlugin.class);
            this.profileCruder = plugin.profileCruder;
            if (profiles != null && !profiles.isEmpty()) {
                if (currentProfileIndex < 0 || currentProfileIndex >= profiles.size()) {
                    currentProfileIndex = 0;
                }
                ProfileView view = profiles.get(currentProfileIndex);
                this.currentProfile = profileCruder.readOrGenerate(view.identification());
            }
        }

        private void save(){
            if (currentProfile == null){
                return;
            }
            profileCruder.update(currentProfile);
        }

        /**
         * Creates a new profile.
         * Should be called asynchronously.
         */
        public void createProfile(){
            String randomIdentification = UUID.randomUUID().toString();
            this.profileCruder.createAndUpdate(randomIdentification);
            String randomFruitName = randomFruitName();
            this.profiles.add(new ProfileView(randomIdentification, randomFruitName));
        }

        @Override
        @NotNull
        public String getIdentification() {
            return identification;
        }

        /**
         * Retrieves the currently selected PersonProfile.
         *
         * @return The current PersonProfile.
         */
        @NotNull
        public PersonProfile getCurrentProfile() {
            return currentProfile;
        }

        public List<ProfileView> getProfiles() {
            return profiles;
        }

        public int getCurrentProfileIndex() {
            return currentProfileIndex;
        }

        public void switchToProfile(int index) {
            ProfileView target = profiles.get(index);
            Runnable runnable = () -> {
                save();
                currentProfile = profileCruder.readOrGenerate(target.identification());
                this.currentProfileIndex = index;
            };
            if (Bukkit.isPrimaryThread()){
                Bukkit.getScheduler().runTaskAsynchronously(plugin, runnable);
            } else {
                runnable.run();
            }
        }
    }

    /**
     * A lightweight view of a profile stored within an Account.
     */
    public record ProfileView(String identification, String name) {
    }

    /**
     * Detailed profile data for a person.
     */
    public static class PersonProfile implements Crudable {
        private final String identification;
        private final long dateOfBirthEpochMilli;
        private boolean isMale = true;

        public PersonProfile(String identification) {
            this.identification = identification;
            this.dateOfBirthEpochMilli = Instant.now().toEpochMilli();
        }

        @Override
        @NotNull
        public String getIdentification() {
            return identification;
        }

        public boolean isMale() {
            return isMale;
        }

        public void setMale(boolean male) {
            this.isMale = male;
        }

        public long getDateOfBirthEpochMilli() {
            return dateOfBirthEpochMilli;
        }
    }
}
```