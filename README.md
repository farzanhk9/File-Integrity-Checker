import os0
import hashlib
import json

HASH_FILE = "file_hashes.json"


def calculate_hash(filepath):
    sha256 = hashlib.sha256()
    try:
        with open(filepath, "rb") as f:
            while chunk := f.read(8192):
                sha256.update(chunk)
        return sha256.hexdigest()
    except:
        return None


def scan_directory(directory):
    file_hashes = {}
    for root, _, files in os.walk(directory):
        for file in files:
            path = os.path.join(root, file)
            file_hash = calculate_hash(path)
            if file_hash:
                file_hashes[path] = file_hash
    return file_hashes


def save_hashes(hashes):
    with open(HASH_FILE, "w") as f:
        json.dump(hashes, f, indent=4)


def load_hashes():
    if not os.path.exists(HASH_FILE):
        return {}
    with open(HASH_FILE, "r") as f:
        return json.load(f)


def compare_hashes(old_hashes, new_hashes):
    print("\n--- Integrity Report ---\n")

    for path in old_hashes:
        if path not in new_hashes:
            print(f"[DELETED] {path}")
        elif old_hashes[path] != new_hashes[path]:
            print(f"[MODIFIED] {path}")

    for path in new_hashes:
        if path not in old_hashes:
            print(f"[NEW FILE] {path}")


def main():
    directory = input("Enter directory to monitor: ").strip()

    print("\n1. Create baseline")
    print("2. Check integrity")
    choice = input("Choose option: ")

    if choice == "1":
        hashes = scan_directory(directory)
        save_hashes(hashes)
        print("Baseline created successfully.")
    elif choice == "2":
        old_hashes = load_hashes()
        new_hashes = scan_directory(directory)
        compare_hashes(old_hashes, new_hashes)
    else:
        print("Invalid option.")


if __name__ == "__main__":
    main()
