import json
import os
from datetime import datetime

FILE_PATH = "aura_points.json"
DEFAULT_AURA = 0

def load_data():
    if os.path.exists(FILE_PATH):
        try:
            with open(FILE_PATH, "r") as f:
                return json.load(f)
        except json.JSONDecodeError:
            return {}
    return {}

def save_data(data):
    with open(FILE_PATH, "w") as f:
        json.dump(data, f, indent=2)

def get_name(prompt="Enter name: "):
    name = input(prompt).strip()
    if not name:
        print("Name can't be empty.")
        return None
    return name

def ensure_person(data, name):
    if name not in data:
        data[name] = {
            "aura": DEFAULT_AURA,
            "history": []
        }
        print(f"Created '{name}' with {DEFAULT_AURA} aura.")

def add_aura(data):
    name = get_name()
    if not name:
        return
    ensure_person(data, name)

    amt_str = input("How much aura gained/lost? (negative to subtract): ").strip()
    try:
        amt = int(amt_str)
    except ValueError:
        print("Please enter a whole number.")
        return

    reason = input("Why? ").strip()
    if not reason:
        reason = "No reason provided"

    data[name]["aura"] += amt

    entry = {
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "change": amt,
        "reason": reason
    }

    data[name]["history"].append(entry)

    print(f"{name}: {data[name]['aura']} aura")
    save_data(data)

def show_one(data):
    name = get_name()
    if not name:
        return
    if name not in data:
        print(f"'{name}' not found.")
        return

    print(f"\n{name}: {data[name]['aura']} aura")
    print("History:")
    for entry in data[name]["history"]:
        sign = "+" if entry["change"] >= 0 else ""
        print(f"  [{entry['timestamp']}] {sign}{entry['change']} — {entry['reason']}")
    print()

def show_all(data):
    if not data:
        print("No people yet.")
        return

    print("\nAura leaderboard:")
    sorted_people = sorted(data.items(), key=lambda x: x[1]["aura"], reverse=True)
    for name, info in sorted_people:
        print(f"  {name}: {info['aura']}")
    print()

def delete_person(data):
    name = get_name()
    if not name:
        return
    if name in data:
        del data[name]
        save_data(data)
        print(f"Deleted '{name}'.")
    else:
        print(f"'{name}' not found.")

def main():
    data = load_data()
    print("Aura Tracker (saved to aura_points.json)")
    print(f"Everyone starts at {DEFAULT_AURA} aura.\n")

    while True:
        print("Choose an option:")
        print("  1) Add/Subtract aura (with reason)")
        print("  2) Show one person (with history)")
        print("  3) Show everyone (leaderboard)")
        print("  4) Delete person")
        print("  5) Quit")

        choice = input("> ").strip()

        if choice == "1":
            add_aura(data)
        elif choice == "2":
            show_one(data)
        elif choice == "3":
            show_all(data)
        elif choice == "4":
            delete_person(data)
        elif choice == "5":
            print("Bye!")
            break
        else:
            print("Invalid choice.\n")

if __name__ == "__main__":
    main()
