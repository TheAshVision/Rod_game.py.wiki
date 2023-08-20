Welcome to the Rod_game.py wiki!
import random

def play_game(player_choice):
    choices = ["rock", "paper", "scissors"]
    computer_choice = random.choice(choices)
    
    print(f"Your choice: {player_choice}")
    print(f"Computer's choice: {computer_choice}")
    
    if player_choice == computer_choice:
        print("It's a tie!")
    elif (player_choice == "rock" and computer_choice == "scissors") or \
         (player_choice == "paper" and computer_choice == "rock") or \
         (player_choice == "scissors" and computer_choice == "paper"):
        print("You win!")
    else:
        print("Computer wins!")

def main():
    print("Welcome to Rock, Paper, Scissors!")
    player_choice = input("Enter your choice (rock/paper/scissors): ").lower()
    
    if player_choice in ["rock", "paper", "scissors"]:
        play_game(player_choice)
    else:
        print("Invalid choice. Please choose rock, paper, or scissors.")

if __name__ == "__main__":
    main()

