import json
from datetime import datetime
from pathlib import Path

DATA_FILE = Path("warranty_claims.json")

STATUSES = [
    "Submitted",
    "Under Review",
    "Approved",
    "Rejected",
    "Resolved"
]


def load_claims():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, list):
            return data
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not read the data file.")

    return []


def save_claims(claims):
    DATA_FILE.write_text(
        json.dumps(claims, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def valid_date(value):
    try:
        datetime.strptime(value, "%Y-%m-%d")
        return True
    except ValueError:
        return False


def next_id(claims):
    return max(
        (claim.get("id", 0) for claim in claims),
        default=0
    ) + 1


def add_claim(claims):
    product = input("Product name: ").strip()
    reference = input("Claim reference: ").strip()
    issue = input("Describe the problem: ").strip()
    date = input("Submission date (YYYY-MM-DD): ").strip()

    if not product or not reference or not issue:
        print("All fields except optional notes are required.")
        return

    if not valid_date(date):
        print("Invalid date format.")
        return

    if any(c.get("reference", "").lower() == reference.lower()
           for c in claims):
        print("This claim reference already exists.")
        return

    claims.append({
        "id": next_id(claims),
        "product": product,
        "reference": reference,
        "issue": issue,
        "date": date,
        "status": "Submitted",
        "notes": ""
    })

    save_claims(claims)
    print("Warranty claim recorded.")


def list_claims(claims):
    if not claims:
        print("No claims found.")
        return

    for claim in claims:
        print(
            f"[{claim.get('id')}] {claim.get('product')} | "
            f"Reference: {claim.get('reference')} | "
            f"Date: {claim.get('date')} | "
            f"Status: {claim.get('status')}"
        )


def update_status(claims):
    list_claims(claims)

    try:
        claim_id = int(input("Claim ID: "))
    except ValueError:
        print("Enter a valid number.")
        return

    claim = next(
        (item for item in claims if item.get("id") == claim_id),
        None
    )

    if claim is None:
        print("Claim not found.")
        return

    print("\nAvailable statuses:")
    for index, status in enumerate(STATUSES, start=1):
        print(f"{index}. {status}")

    try:
        choice = int(input("Choose status: "))
        if not 1 <= choice <= len(STATUSES):
            raise ValueError
    except ValueError:
        print("Invalid status selection.")
        return

    claim["status"] = STATUSES[choice - 1]
    save_claims(claims)
    print("Claim status updated.")


def add_note(claims):
    list_claims(claims)

    try:
        claim_id = int(input("Claim ID: "))
    except ValueError:
        print("Enter a valid number.")
        return

    claim = next(
        (item for item in claims if item.get("id") == claim_id),
        None
    )

    if claim is None:
        print("Claim not found.")
        return

    claim["notes"] = input("Enter claim notes: ").strip()
    save_claims(claims)
    print("Notes saved.")


def search_claims(claims):
    keyword = input("Search by product or reference: ").strip().lower()

    if not keyword:
        print("Enter a search term.")
        return

    results = [
        claim for claim in claims
        if keyword in claim.get("product", "").lower()
        or keyword in claim.get("reference", "").lower()
    ]

    if not results:
        print("No matching claims found.")
        return

    for claim in results:
        print(
            f"[{claim.get('id')}] {claim.get('product')} | "
            f"{claim.get('reference')} | {claim.get('status')}"
        )


def delete_claim(claims):
    list_claims(claims)

    try:
        claim_id = int(input("Claim ID to delete: "))
    except ValueError:
        print("Enter a valid number.")
        return

    updated = [
        claim for claim in claims
        if claim.get("id") != claim_id
    ]

    if len(updated) == len(claims):
        print("Claim not found.")
        return

    claims[:] = updated
    save_claims(claims)
    print("Claim deleted.")


def main():
    claims = load_claims()

    while True:
        print("\n=== Warranty Claim Tracker ===")
        print("1. Add claim")
        print("2. List claims")
        print("3. Update claim status")
        print("4. Add or edit claim notes")
        print("5. Search claims")
        print("6. Delete claim")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_claim(claims)
        elif choice == "2":
            list_claims(claims)
        elif choice == "3":
            update_status(claims)
        elif choice == "4":
            add_note(claims)
        elif choice == "5":
            search_claims(claims)
        elif choice == "6":
            delete_claim(claims)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
