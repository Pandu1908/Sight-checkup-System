# Sight Checkup System

print("👁️ Welcome to the Sight Checkup System 👁️")
print("------------------------------------------")

name = input("Enter your name: ")

print("\nRead the following characters carefully:")
print("1. A")
print("2. E")
print("3. P")
print("4. T")
print("5. O")

correct_answers = ["A", "E", "P", "T", "O"]
score = 0

for i in range(5):
    answer = input(f"Identify character {i + 1}: ").upper()

    if answer == correct_answers[i]:
        score += 1

print("\n---------- RESULT ----------")
print("Name:", name)
print("Score:", score, "/ 5")

if score == 5:
    print("✅ Your basic sight check result is good.")
elif score >= 3:
    print("⚠️ Your result is moderate. Consider getting an eye examination.")
else:
    print("❗ You may need a professional eye checkup.")

print("\nNote: This is only a basic screening program, not a medical diagnosis.")
