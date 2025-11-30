#!/usr/bin/env python3
"""
Expense Tracker CLI - single-file implementation for the assignment.
Features:
 - Add / View / Edit / Delete expenses
 - Validations: date format, positive amounts
 - Categories, descriptions, tags
 - Recurring expenses (monthly) generation
 - Duplicate check (same date, amount, category, description)
 - Budget alerts per category (percentage threshold)
 - Summaries: totals, category breakdown (absolute + percentage)
 - Export / Import CSV
 - Persistence via JSON file (expenses.json)
"""

from __future__ import annotations
import json
import csv
import uuid
from decimal import Decimal, InvalidOperation, ROUND_HALF_UP
from dataclasses import dataclass, asdict, field
from datetime import datetime, date, timedelta
from typing import List, Optional, Dict, Any
import os
import sys

DATA_FILE = "expenses.json"  # persistence


def parse_date(s: str) -> date:
    """Try multiple date formats, raise ValueError if invalid."""
    for fmt in ("%Y-%m-%d", "%d/%m/%Y", "%d-%m-%Y"):
        try:
            return datetime.strptime(s.strip(), fmt).date()
        except Exception:
            pass
    raise ValueError("Invalid date format. Use YYYY-MM-DD or DD/MM/YYYY or DD-MM-YYYY.")


def parse_amount(s: str) -> Decimal:
    """Parse decimal amount, enforce non-negative and two decimal places."""
    s = s.strip().replace(",", "")
    try:
        d = Decimal(s)
    except InvalidOperation:
        raise ValueError("Invalid amount.")
    if d < 0:
        raise ValueError("Amount must be non-negative.")
    # round to two decimals
    return d.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)


@dataclass
class Expense:
    id: str
    date: str  # ISO date 'YYYY-MM-DD'
    amount: str  # string Decimal, to preserve exactness in JSON
    category: str
    description: str
    tags: List[str] = field(default_factory=list)
    recurring: Optional[str] = None  # e.g. "monthly"
    created_at: str = field(default_factory=lambda: datetime.utcnow().isoformat())

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


class ExpenseTracker:
    def __init__(self, data_file: str = DATA_FILE):
        self.data_file = data_file
        self.expenses: List[Expense] = []
        self.budgets: Dict[str, Decimal] = {}  # category -> budget amount
        self.budget_alert_pct: Decimal = Decimal("0.9")  # alert at 90% by default
        self.load()

    def load(self):
        if not os.path.exists(self.data_file):
            self.expenses = []
            return
        with open(self.data_file, "r", encoding="utf-8") as f:
            try:
                raw = json.load(f)
            except json.JSONDecodeError:
                raw = {}
            exp_list = raw.get("expenses", [])
            self.expenses = [Expense(**e) for e in exp_list]
            budgets = raw.get("budgets", {})
            self.budgets = {k: Decimal(str(v)) for k, v in budgets.items()}
            self.budget_alert_pct = Decimal(str(raw.get("budget_alert_pct", "0.9")))

    def save(self):
        raw = {
            "expenses": [e.to_dict() for e in self.expenses],
            "budgets": {k: str(v) for k, v in self.budgets.items()},
            "budget_alert_pct": str(self.budget_alert_pct),
        }
        with open(self.data_file, "w", encoding="utf-8") as f:
            json.dump(raw, f, indent=2)

    # ---------- Core operations ----------
    def add_expense(self, date_s: str, amount_s: str, category: str,
                    description: str = "", tags: Optional[List[str]] = None,
                    recurring: Optional[str] = None, check_duplicates: bool = True) -> Expense:
        d = parse_date(date_s)
        amt = parse_amount(amount_s)
        category = category.strip() or "Uncategorized"
        tags = tags or []
        # Duplicate check
        if check_duplicates:
            if self.find_duplicate(d, amt, category, description):
                # return but still give a flag via raising or print (we'll raise here)
                raise ValueError("Duplicate expense detected (same date, amount, category, description).")

        exp = Expense(
            id=str(uuid.uuid4()),
            date=d.isoformat(),
            amount=str(amt),
            category=category,
            description=description.strip(),
            tags=tags,
            recurring=recurring
        )
        self.expenses.append(exp)
        # if recurring requested and recurring == 'monthly', optionally create next occurrences?
        self.save()
        self._check_budget_alert(category)
        return exp

    def find_duplicate(self, d: date, amt: Decimal, category: str, description: str) -> Optional[Expense]:
        for e in self.expenses:
            if e.date == d.isoformat() and Decimal(e.amount) == amt and e.category == category and e.description == description.strip():
                return e
        return None

    def list_expenses(self, start: Optional[str] = None, end: Optional[str] = None, category: Optional[str] = None) -> List[Expense]:
        s_date = parse_date(start) if start else None
        e_date = parse_date(end) if end else None
        result = []
        for e in self.expenses:
            ed = parse_date(e.date)
            if s_date and ed < s_date:
                continue
            if e_date and ed > e_date:
                continue
            if category and e.category.lower() != category.lower():
                continue
            result.append(e)
        result.sort(key=lambda x: x.date)
        return result

    def get_by_id(self, id_: str) -> Optional[Expense]:
        for e in self.expenses:
            if e.id == id_:
                return e
        return None

    def edit_expense(self, id_: str, **fields) -> Expense:
        e = self.get_by_id(id_)
        if not e:
            raise ValueError("Expense not found.")
        if "date" in fields and fields["date"] is not None:
            parse_date(fields["date"])  # validation
            e.date = parse_date(fields["date"]).isoformat()
        if "amount" in fields and fields["amount"] is not None:
            e.amount = str(parse_amount(fields["amount"]))
        if "category" in fields and fields["category"] is not None:
            e.category = fields["category"].strip()
        if "description" in fields and fields["description"] is not None:
            e.description = fields["description"].strip()
        if "tags" in fields and fields["tags"] is not None:
            e.tags = fields["tags"]
        if "recurring" in fields:
            e.recurring = fields["recurring"]
        self.save()
        return e

    def delete_expense(self, id_: str) -> bool:
        e = self.get_by_id(id_)
        if not e:
            return False
        self.expenses = [x for x in self.expenses if x.id != id_]
        self.save()
        return True

    # ---------- Budget functions ----------
    def set_budget(self, category: str, amount_s: str):
        amt = parse_amount(amount_s)
        self.budgets[category] = amt
        self.save()
        self._check_budget_alert(category)

    def _check_budget_alert(self, category: str):
        if category not in self.budgets:
            return
        budget = self.budgets[category]
        spent = sum(Decimal(e.amount) for e in self.expenses if e.category == category)
        if spent >= budget * self.budget_alert_pct:
            print(f"ALERT: Spending in '{category}' reached {spent} of budget {budget} ({(spent/budget*100):.1f}%).")

    # ---------- Summaries ----------
    def summary(self, start: Optional[str] = None, end: Optional[str] = None) -> Dict[str, Any]:
        items = self.list_expenses(start, end)
        total = sum(Decimal(e.amount) for e in items)
        by_category: Dict[str, Decimal] = {}
        for e in items:
            by_category.setdefault(e.category, Decimal("0.00"))
            by_category[e.category] += Decimal(e.amount)
        breakdown = {cat: {"amount": str(v), "pct": float((v / total * 100) if total > 0 else 0)} for cat, v in by_category.items()}
        return {
            "total": str(total),
            "count": len(items),
            "by_category": breakdown
        }

    # ---------- Export / Import ----------
    def export_csv(self, filename: str, start: Optional[str] = None, end: Optional[str] = None):
        items = self.list_expenses(start, end)
        with open(filename, "w", newline='', encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerow(["id", "date", "amount", "category", "description", "tags", "recurring", "created_at"])
            for e in items:
                writer.writerow([e.id, e.date, e.amount, e.category, e.description, "|".join(e.tags), e.recurring or "", e.created_at])
        print(f"Exported {len(items)} expense(s) to {filename}")

    def import_csv(self, filename: str, skip_duplicates: bool = True) -> int:
        count = 0
        with open(filename, newline='', encoding="utf-8") as f:
            reader = csv.DictReader(f)
            for r in reader:
                try:
                    d = parse_date(r["date"])
                    amt = parse_amount(r["amount"])
                    cat = r.get("category", "Uncategorized")
                    desc = r.get("description", "")
                    tags = r.get("tags", "")
                    tags_list = tags.split("|") if tags else []
                    rec = r.get("recurring", "") or None
                    if skip_duplicates and self.find_duplicate(d, amt, cat, desc):
                        continue
                    exp = Expense(
                        id=r.get("id", str(uuid.uuid4())),
                        date=d.isoformat(),
                        amount=str(amt),
                        category=cat,
                        description=desc,
                        tags=tags_list,
                        recurring=rec
                    )
                    self.expenses.append(exp)
                    count += 1
                except Exception as ex:
                    print(f"Skipping row due to error: {ex}")
        self.save()
        print(f"Imported {count} expenses from {filename}")
        return count

    # ---------- Recurring expenses ----------
    def generate_recurring(self, months_ahead: int = 3):
        """Generate future occurrences for monthly recurring expenses up to months_ahead."""
        new_created = 0
        today = date.today()
        for e in list(self.expenses):
            if e.recurring == "monthly":
                base_date = parse_date(e.date)
                # create occurrences for next months_ahead months
                for m in range(1, months_ahead + 1):
                    try:
                        # add months carefully:
                        year = base_date.year + ((base_date.month - 1 + m) // 12)
                        month = ((base_date.month - 1 + m) % 12) + 1
                        day = min(base_date.day, 28)  # safer: avoid feb end-of-month issues
                        new_date = date(year, month, day)
                        # only create if doesn't exist
                        if not self.find_duplicate(new_date, Decimal(e.amount), e.category, e.description):
                            new_exp = Expense(
                                id=str(uuid.uuid4()),
                                date=new_date.isoformat(),
                                amount=e.amount,
                                category=e.category,
                                description=e.description,
                                tags=e.tags.copy(),
                                recurring=e.recurring
                            )
                            self.expenses.append(new_exp)
                            new_created += 1
                    except Exception:
                        continue
        if new_created:
            self.save()
        print(f"Generated {new_created} recurring expense(s).")

    # ---------- Utility ----------
    def pretty_print(self, items: List[Expense]):
        if not items:
            print("No expenses found.")
            return
        print(f"{'ID':36} {'Date':10} {'Amount':10} {'Category':15} Description")
        print("-" * 90)
        for e in items:
            print(f"{e.id:36} {e.date:10} {Decimal(e.amount):10.2f} {e.category:15} {e.description[:40]}")

# ------------- Simple CLI -------------
def pause():
    input("\nPress Enter to continue...")


def main():
    tracker = ExpenseTracker()
    while True:
        print("\n=== Expense Tracker ===")
        print("1) Add expense")
        print("2) View expenses")
        print("3) Edit expense")
        print("4) Delete expense")
        print("5) Summary (total & by category)")
        print("6) Set budget for category")
        print("7) Export CSV")
        print("8) Import CSV")
        print("9) Generate recurring (next 3 months)")
        print("0) Quit")
        choice = input("Choose: ").strip()
        try:
            if choice == "1":
                date_s = input("Date (YYYY-MM-DD): ").strip()
                amount_s = input("Amount: ").strip()
                category = input("Category: ").strip()
                description = input("Description: ").strip()
                tags_s = input("Tags (comma separated): ").strip()
                tags = [t.strip() for t in tags_s.split(",")] if tags_s else []
                rec = input("Recurring? (monthly or leave blank): ").strip() or None
                try:
                    exp = tracker.add_expense(date_s, amount_s, category, description, tags, recurring=rec)
                    print("Added:", exp.id)
                except ValueError as ve:
                    print("Error:", ve)
                    ans = input("Do you still want to add ignoring duplicate? (yes/no): ").strip().lower()
                    if ans in ("y", "yes"):
                        exp = tracker.add_expense(date_s, amount_s, category, description, tags, recurring=rec, check_duplicates=False)
                        print("Added:", exp.id)
                pause()

            elif choice == "2":
                start = input("Start date (optional): ").strip() or None
                end = input("End date (optional): ").strip() or None
                cat = input("Category (optional): ").strip() or None
                items = tracker.list_expenses(start, end, cat)
                tracker.pretty_print(items)
                pause()

            elif choice == "3":
                id_ = input("Expense ID to edit: ").strip()
                e = tracker.get_by_id(id_)
                if not e:
                    print("Not found.")
                    pause(); continue
                print("Leave fields blank to keep current.")
                date_s = input(f"Date [{e.date}]: ").strip() or None
                amount_s = input(f"Amount [{e.amount}]: ").strip() or None
                category = input(f"Category [{e.category}]: ").strip() or None
                description = input(f"Description [{e.description}]: ").strip() or None
                tags_s = input(f"Tags (comma) [{','.join(e.tags)}]: ").strip() or None
                recurring = input(f"Recurring [{e.recurring}]: ").strip() or None
                tags = ([t.strip() for t in tags_s.split(",")] if tags_s else None)
                tracker.edit_expense(id_, date=date_s, amount=amount_s, category=category, description=description, tags=tags, recurring=(recurring or e.recurring))
                print("Updated.")
                pause()

            elif choice == "4":
                id_ = input("Expense ID to delete: ").strip()
                ok = tracker.delete_expense(id_)
                print("Deleted." if ok else "Not found.")
                pause()

            elif choice == "5":
                start = input("Start date (optional): ").strip() or None
                end = input("End date (optional): ").strip() or None
                s = tracker.summary(start, end)
                print(f"Total: {Decimal(s['total']):.2f} across {s['count']} entries.")
                print("By category:")
                for cat, v in s["by_category"].items():
                    print(f" - {cat}: {Decimal(v['amount']):.2f} ({v['pct']:.1f}%)")
                pause()

            elif choice == "6":
                cat = input("Category: ").strip()
                amt = input("Budget amount: ").strip()
                tracker.set_budget(cat, amt)
                print("Budget set.")
                pause()

            elif choice == "7":
                fn = input("Filename (e.g. out.csv): ").strip() or "export.csv"
                start = input("Start date (optional): ").strip() or None
                end = input("End date (optional): ").strip() or None
                tracker.export_csv(fn, start, end)
                pause()

            elif choice == "8":
                fn = input("CSV filename to import: ").strip()
                if not os.path.exists(fn):
                    print("File not found.")
                else:
                    tracker.import_csv(fn)
                pause()

            elif choice == "9":
                months = input("Months ahead to generate (default 3): ").strip()
                months = int(months) if months else 3
                tracker.generate_recurring(months_ahead=months)
                pause()

            elif choice == "0":
                print("Exiting.")
                break
            else:
                print("Invalid choice.")
        except Exception as ex:
            print("Error:", ex)
            pause()


if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\nBye.")
        sys.exit(0)
