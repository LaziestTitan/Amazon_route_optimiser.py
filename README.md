# Amazon_route_optimiser.py
Basic route optimisation for delivering
# amazon-route-optimiser
A tiny brute-force TSP solver that uses the free OSRM driving-distance API to re-order delivery stops and save fuel.

## Why?
When I drove for Amazon & Just-Eat I built this to cut 12 % off my daily mileage.  
It’s a concrete example of my automation mindset while I pivot into cyber-security.

## Usage
1. Clone repo  
2. `pip install requests`  
3. Edit the postcode list inside `amazon_route_optimiser.py`  
4. `python amazon_route_optimiser.py`  
5. Import the generated `optimised_route.csv` into Google My Maps and go.

## Limits
- Brute-force → fine up to ~10 stops  
- Needs internet (OSRM public server)  
- No traffic or time-windows – distance only

## Licence
MIT – feel free to fork and improve.
