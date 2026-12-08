"""Emergency shelter tracker with atomic transfers and replayable occupancy."""
import sys
from datetime import datetime


class ShelterError(Exception):
    pass


class DuplicateShelterError(ShelterError): pass
class ShelterNotFoundError(ShelterError): pass
class CapacityExceededError(ShelterError): pass
class DepartureExceedsOccupancyError(ShelterError): pass
class MissingFacilityError(ShelterError): pass
class DuplicatePersonError(ShelterError): pass


def _text(value, label):
    value = str(value).strip()
    if not value:
        raise ValueError(f"{label} cannot be empty. Please enter a value.")
    return value


def _positive_int(value, label):
    if isinstance(value, bool):
        raise ValueError(f"{label} must be a positive whole number.")
    try:
        n = int(value)
    except (TypeError, ValueError):
        raise ValueError(f"{label} must be a positive whole number.")
    if str(value).strip() != str(n) or n <= 0:
        raise ValueError(f"{label} must be a positive whole number.")
    return n


def _names(values, label, optional=False):
    if isinstance(values, str):
        values = values.split(",")
    result = [_text(x, label) for x in values]
    if not result and not optional:
        raise ValueError(f"{label} cannot be empty. Please enter at least one.")
    if len(set(x.casefold() for x in result)) != len(result):
        raise ValueError(f"{label} must not contain duplicates.")
    if label == "Facilities" or label == "Required facilities":
        invalid = [x for x in result if not any(c.isalpha() for c in x) or
                   any(not (c.isalpha() or c.isspace() or c in "-_") for c in x)]
        if invalid:
            raise ValueError("Facility names must contain words using letters, spaces, hyphens, or underscores.")
    return result


class Shelter:
    def __init__(self, shelter_id, location, capacity, facilities, reserve_pct):
        self.shelter_id = shelter_id
        self.location = location
        self.capacity = capacity
        self.facilities = {f.casefold() for f in facilities}
        self.reserve_pct = reserve_pct
        self.occupants = set()
        self.vulnerable = set()

    @property
    def occupancy(self): return len(self.occupants)
    @property
    def available(self): return self.capacity - self.occupancy
    @property
    def reserved(self): return int(self.capacity * self.reserve_pct / 100)
    @property
    def occupancy_pct(self): return self.occupancy / self.capacity * 100
    @property
    def is_full(self): return self.available == 0


class ShelterTracker:
    def __init__(self, vulnerable_reserve_pct=20, distance_matrix=None):
        if isinstance(vulnerable_reserve_pct, bool) or not isinstance(vulnerable_reserve_pct, (int, float)) or not 0 <= vulnerable_reserve_pct <= 100:
            raise ValueError("Vulnerable reserve percentage must be between 0 and 100.")
        self.default_reserve_pct = vulnerable_reserve_pct
        self.distance_matrix = distance_matrix or {}
        self.shelters = {}
        self.person_location = {}
        self.event_log = []

    def _event(self, kind, **data):
        self.event_log.append({"timestamp": datetime.now().astimezone().isoformat(), "type": kind, **data})

    def register_shelter(self, shelter_id, location, capacity, facilities, reserve_pct=None):
        sid = _text(shelter_id, "Shelter ID")
        loc = _text(location, "Location")
        if not any(c.isalpha() for c in loc) or any(not (c.isalpha() or c.isspace() or c in "-_'.,") for c in loc):
            raise ValueError("Location must contain a place name using letters and ordinary punctuation.")
        cap = _positive_int(capacity, "Capacity")
        fac = _names(facilities, "Facilities")
        pct = self.default_reserve_pct if reserve_pct is None else reserve_pct
        if isinstance(pct, bool) or not isinstance(pct, (int, float)) or not 0 <= pct <= 100:
            raise ValueError("Reserve percentage must be between 0 and 100.")
        if sid in self.shelters:
            raise DuplicateShelterError(f"Shelter '{sid}' already exists.")
        self.shelters[sid] = Shelter(sid, loc, cap, fac, pct)
        self._event("register", shelter_id=sid, location=loc, capacity=cap,
                    facilities=sorted(self.shelters[sid].facilities), reserve_pct=pct)
        return self.shelters[sid]

    def _get(self, sid):
        sid = _text(sid, "Shelter ID")
        if sid not in self.shelters: raise ShelterNotFoundError(f"Shelter '{sid}' not found.")
        return self.shelters[sid]

    def _validate_people(self, person_ids):
        ids = _names(person_ids, "Person IDs")
        already = [p for p in ids if p in self.person_location]
        if already: raise DuplicatePersonError(f"Already sheltered: {', '.join(already)}")
        return ids

    def record_arrival(self, shelter_id, person_ids, required_facilities=(), vulnerable_ids=()):
        shelter = self._get(shelter_id)
        ids = self._validate_people(person_ids)
        vulnerable = set(_names(vulnerable_ids, "Vulnerable person IDs", optional=True))
        if not vulnerable <= set(ids): raise ValueError("Vulnerable IDs must be included in the arriving person IDs.")
        need = {x.casefold() for x in _names(required_facilities, "Required facilities", optional=True)}
        missing = need - shelter.facilities
        if missing: raise MissingFacilityError(f"{shelter.shelter_id} lacks: {', '.join(sorted(missing))}")
        if len(ids) > shelter.available: raise CapacityExceededError(f"{shelter.shelter_id} has {shelter.available} free spots.")
        regular_now = len(shelter.occupants - shelter.vulnerable)
        regular_arrivals = len(set(ids) - vulnerable)
        regular_limit = shelter.capacity - shelter.reserved
        if regular_now + regular_arrivals > regular_limit:
            raise CapacityExceededError(f"Regular capacity is reserved: only {max(0, regular_limit-regular_now)} non-reserved spot(s) remain.")
        for p in ids:
            shelter.occupants.add(p); self.person_location[p] = shelter.shelter_id
        shelter.vulnerable.update(vulnerable)
        self._event("arrival", shelter_id=shelter.shelter_id, person_ids=ids, vulnerable_ids=sorted(vulnerable))

    def record_departure(self, shelter_id, person_ids):
        shelter = self._get(shelter_id); ids = _names(person_ids, "Person IDs")
        absent = [p for p in ids if p not in shelter.occupants]
        if absent: raise DepartureExceedsOccupancyError(f"Not registered in {shelter.shelter_id}: {', '.join(absent)}")
        for p in ids:
            shelter.occupants.remove(p); shelter.vulnerable.discard(p); del self.person_location[p]
        self._event("departure", shelter_id=shelter.shelter_id, person_ids=ids)

    def transfer(self, source_id, destination_id, person_ids, required_facilities=()):
        """Move a group atomically, preserving vulnerable flags and logging one event."""
        source = self._get(source_id); dest = self._get(destination_id)
        if source is dest: raise ValueError("Source and destination shelters must differ.")
        ids = _names(person_ids, "Person IDs")
        absent = [p for p in ids if p not in source.occupants]
        if absent: raise DepartureExceedsOccupancyError(f"Not in source shelter: {', '.join(absent)}")
        need = {x.casefold() for x in _names(required_facilities, "Required facilities", optional=True)}
        if not need <= dest.facilities: raise MissingFacilityError(f"Destination lacks: {', '.join(sorted(need-dest.facilities))}")
        if len(ids) > dest.available: raise CapacityExceededError(f"Destination has {dest.available} free spots.")
        vulnerable = set(ids) & source.vulnerable
        regular_now = len(dest.occupants - dest.vulnerable)
        regular_in = len(set(ids) - vulnerable)
        if regular_now + regular_in > dest.capacity - dest.reserved:
            raise CapacityExceededError("Destination's non-reserved capacity would be exceeded.")
        # All checks complete before any state changes: commit both sides together.
        for p in ids: source.occupants.remove(p); source.vulnerable.discard(p)
        for p in ids: dest.occupants.add(p); self.person_location[p] = dest.shelter_id
        dest.vulnerable.update(vulnerable)
        self._event("transfer", source_id=source.shelter_id, destination_id=dest.shelter_id,
                    person_ids=ids, vulnerable_ids=sorted(vulnerable))

    def suggest_shelter(self, party_size, required_facilities=(), location=None, vulnerable_count=0):
        size = _positive_int(party_size, "Party size")
        vc = int(vulnerable_count)
        if vc < 0 or vc > size: raise ValueError("Vulnerable count must be between zero and party size.")
        need = {x.casefold() for x in _names(required_facilities, "Required facilities", optional=True)}
        if location is not None: location = _text(location, "Preferred location")
        candidates = []
        for s in self.shelters.values():
            if s.available < size or not need <= s.facilities: continue
            regular_free = s.capacity - s.reserved - len(s.occupants - s.vulnerable)
            if regular_free < size - vc: continue
            key = (location is None or s.location.casefold() != location.casefold(),
                   -len(need & s.facilities), -s.available,
                   self.distance_matrix.get(location, {}).get(s.shelter_id, float("inf")) if location else 0,
                   s.shelter_id)
            candidates.append((key, s))
        return min(candidates, key=lambda pair: pair[0])[1] if candidates else None

    def occupancy_at(self, timestamp):
        """Replay logged operations through an ISO timestamp; returns shelter -> people."""
        cutoff = datetime.fromisoformat(timestamp)
        state = {}
        for event in self.event_log:
            if datetime.fromisoformat(event["timestamp"]) > cutoff: break
            kind = event["type"]
            if kind == "register": state[event["shelter_id"]] = set()
            elif kind == "arrival": state[event["shelter_id"]].update(event["person_ids"])
            elif kind == "departure": state[event["shelter_id"]].difference_update(event["person_ids"])
            elif kind == "transfer":
                state[event["source_id"]].difference_update(event["person_ids"])
                state[event["destination_id"]].update(event["person_ids"])
        return {sid: frozenset(people) for sid, people in state.items()}

    def full_shelters(self): return [s for s in self.shelters.values() if s.is_full]

    def occupancy_report(self):
        lines = [f"{'ID':<12}{'Location':<20}{'Occ/Cap':<12}{'Occ %':>7}  Reserve  Facilities"]
        for s in self.shelters.values():
            lines.append(f"{s.shelter_id:<12}{s.location:<20}{s.occupancy}/{s.capacity:<9}{s.occupancy_pct:>6.1f}%  {s.reserved:<7} {', '.join(sorted(s.facilities))}")
        return "\n".join(lines)


def _split(prompt, optional=False):
    value = input(prompt).strip()
    if not value and optional: return []
    return _names(value.split(","), prompt.rstrip(": "))


def run_menu():
    t = ShelterTracker()
    menu = "\n=== Emergency Shelter Tracker ===\n1. Register shelter\n2. Record arrival\n3. Record departure\n4. Suggest shelter\n5. Occupancy report\n6. Transfer between shelters\n7. Replay occupancy at a time\n0. Exit\n"
    while True:
        print(menu)
        try:
            choice = _text(input("Choose: "), "Choice")
            if choice == "0": break
            if choice == "1":
                sid = _text(input("Shelter ID: "), "Shelter ID")
                loc = _text(input("Location: "), "Location")
                cap = _positive_int(input("Capacity: "), "Capacity")
                fac = _split("Facilities (comma-separated): ")
                reserve = input("Vulnerable reserve percentage [20]: ").strip()
                t.register_shelter(sid, loc, cap, fac, float(reserve) if reserve else None); print("Registered.")
            elif choice == "2":
                sid = _text(input("Shelter ID: "), "Shelter ID"); ids = _split("Person IDs (comma-separated): ")
                need = _split("Required facilities (optional): ", True); vuln = _split("Vulnerable person IDs (optional): ", True)
                t.record_arrival(sid, ids, need, vuln); print("Arrival recorded.")
            elif choice == "3":
                t.record_departure(_text(input("Shelter ID: "), "Shelter ID"), _split("Person IDs: ")); print("Departure recorded.")
            elif choice == "4":
                size = _positive_int(input("Party size: "), "Party size"); need = _split("Required facilities (optional): ", True)
                loc = input("Preferred location (optional): ").strip() or None
                vc = int(input("Vulnerable people in party [0]: ").strip() or "0")
                s = t.suggest_shelter(size, need, loc, vc)
                print(f"Suggested: {s.shelter_id} in {s.location} ({s.available} spots free)" if s else "No shelter matches those requirements.")
            elif choice == "5": print(t.occupancy_report())
            elif choice == "6":
                src = _text(input("From shelter ID: "), "Source shelter"); dst = _text(input("To shelter ID: "), "Destination shelter")
                ids = _split("Person IDs: "); need = _split("Required facilities (optional): ", True)
                t.transfer(src, dst, ids, need); print("Transfer completed atomically.")
            elif choice == "7":
                stamp = _text(input("ISO timestamp: "), "Timestamp")
                for sid, people in t.occupancy_at(stamp).items(): print(f"{sid}: {', '.join(sorted(people)) or 'empty'}")
            else: print("Invalid choice. Please enter a listed option.")
        except (ShelterError, ValueError) as e: print(f"Error: {e}")


if __name__ == "__main__":
    run_menu()
