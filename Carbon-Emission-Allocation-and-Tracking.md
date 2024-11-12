## Carbon Emission Allocation and Tracking

For allocating emissions from shared spaces or multi-tenant buildings, firstly, I separate the buildings by three types, which are Office Building, Residential Complex, and Retail Center because different types of buildings have different kinds of tenants. Then I use the data of percentage of area each tenant uses with specific emission factor accordingly. After that I calculate total weighted factor for all tenants to properly allocate emissions.

This problem is in the certain kind of building to track the emission or consumption of different kinds of tenants. I consider the area, occupants, and emission factor of the tenants. Users can easily change the tenants by adding or delating the ‘Tenant’ and add additional record of buildings’ water or electricity consumptions. After adding, users can choose the month they want and track the emissions of different tenants.

**Detailed implementation can be found in the `track.py`,`allocate.py` file on GitHub.**