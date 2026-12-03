START

// Initialize game state and room dictionary with directional connections and items
SET rooms = {
    'Foyer': {'North': 'Grand Hall', 'West': 'Kitchen', 'East': 'Dining Room'},
    'Grand Hall': {'South': 'Foyer', 'North': 'Study', 'West': 'Library', 'East': 'Conservatory', 'item': 'Silver Lantern'},
    'Library': {'North': 'Observatory', 'South': 'Kitchen', 'East': 'Grand Hall', 'item': 'Ancient Grimoire'},
    'Conservatory': {'South': 'Dining Room', 'West': 'Grand Hall', 'item': 'Moonstone Amulet'},
    'Dining Room': {'North': 'Conservatory', 'West': 'Foyer', 'item': 'Blessed Chalice'},
    'Kitchen': {'North': 'Library', 'East': 'Foyer', 'item': 'Bundle of Sage'},
    'Study': {'South': 'Grand Hall', 'West': 'Observatory', 'East': 'Crypt', 'item': 'Skeleton Key'},
    'Observatory': {'South': 'Library', 'East': 'Study', 'item': 'Starlight Mirror'},
    'Crypt': {'West': 'Study'}
}

SET current_room = 'Foyer'
SET inventory = []
SET total_items_needed = 7
SET game_active = True

// Main gameplay loop
WHILE game_active IS True:
    // Display player's current status and visible room item
    OUTPUT "You are in the " + current_room
    OUTPUT "Inventory: " + inventory
    IF 'item' IS IN rooms[current_room]:
        OUTPUT "You see a " + rooms[current_room]['item']
    END IF
    OUTPUT "----------------------"

    // Prompt player for command
    OUTPUT "Enter your command (e.g., 'go North' or 'get Silver Lantern'):"
    INPUT user_command
    SPLIT user_command at the first space into action and target (e.g., action = 'go', target = 'North')

    // Handle movement commands
    IF action == 'go':
        IF target IS IN rooms[current_room]:
            SET current_room = rooms[current_room][target]
            OUTPUT "You moved " + target + " into the " + current_room + "."

            // Check win/loss condition using the shared inventory list
            IF current_room == 'Crypt':
                IF LENGTH(inventory) == total_items_needed:
                    OUTPUT "Congratulations! You collected all 7 relics and banished Lord Malakor!"
                ELSE:
                    OUTPUT "Lord Malakor overwhelmed you! You did not collect all the items. Game Over!"
                END IF
                SET game_active = False
            END IF
        ELSE:
            OUTPUT "You can't go that way! Please choose a valid direction."
        END IF

    // Handle item collection commands (connected to get_item.pseudo using shared inventory and target)
    ELSE IF action == 'get':
        IF 'item' IS IN rooms[current_room] AND target == rooms[current_room]['item']:
            IF target IS NOT IN inventory:
                APPEND target TO inventory
                REMOVE 'item' FROM rooms[current_room]
                OUTPUT target + " has been added to your inventory!"
            ELSE:
                OUTPUT "You already collected that item."
            END IF
        ELSE:
            OUTPUT "Can't get " + target + "! That item is not in this room."
        END IF

    ELSE:
        OUTPUT "Invalid command! Please enter 'go [Direction]' or 'get [Item Name]'."
    END IF
END WHILE

END
