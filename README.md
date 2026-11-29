START

// Initialize game state and room dictionary with valid directional connections
SET rooms = {
    'Foyer': {'North': 'Grand Hall', 'West': 'Study'},
    'Grand Hall': {'South': 'Foyer', 'North': 'Conservatory', 'West': 'Library', 'East': 'Dining Room'},
    'Conservatory': {'South': 'Grand Hall'},
    'Library': {'East': 'Grand Hall'},
    'Dining Room': {'West': 'Grand Hall', 'South': 'Kitchen'},
    'Kitchen': {'North': 'Dining Room'},
    'Study': {'East': 'Foyer', 'South': 'Observatory'},
    'Observatory': {'North': 'Study', 'East': 'Crypt'},
    'Crypt': {'West': 'Observatory'}
}

SET current_room = 'Foyer'
SET inventory = []
SET total_items_needed = 7
SET game_active = True

// Main gameplay loop
WHILE game_active IS True:
    // Display player's current status
    OUTPUT "You are in the " + current_room
    OUTPUT "Inventory: " + inventory
    OUTPUT "----------------------"

    // Prompt player for input
    OUTPUT "Enter your move (e.g., 'go North', 'go South', 'go East', 'go West'):"
    INPUT user_command
    SPLIT user_command into action and target (e.g., action = 'go', direction = 'North')

    // Validate command type
    IF action == 'go':
        // Validate whether the direction exists from the current room
        IF direction IS IN rooms[current_room]:
            SET current_room = rooms[current_room][direction]
            OUTPUT "You moved " + direction + " into the " + current_room + "."

            // Check win/loss condition if player enters the villain's room
            IF current_room == 'Crypt':
                IF LENGTH(inventory) == total_items_needed:
                    OUTPUT "Congratulations! You collected all 7 relics and banished Lord Malakor!"
                ELSE:
                    OUTPUT "Lord Malakor overwhelmed you! You did not collect all the items. Game Over!"
                END IF
                SET game_active = False
            END IF
        ELSE:
            // Invalid direction for the current room
            OUTPUT "You can't go that way! Please choose a valid direction."
        END IF
    ELSE:
        // Invalid command keyword
        OUTPUT "Invalid command! Please enter 'go [Direction]'."
    END IF
END WHILE

END