EWFPSfl
 entry in log:
        net = entry.get("network", "unknown")
        typ = entry.get("type", "unknown")
        by_network[net] += 1
        by_type[typ] += 1
        last_by_network[net] = entry
