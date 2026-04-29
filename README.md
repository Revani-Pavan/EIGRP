# EIGRP

Mastering Advanced Routing: EIGRP Configuration & Load Balancing 

What is EIGRP? 
In the simplest terms, EIGRP (Enhanced Interior Gateway Routing Protocol) is a "smart" routing protocol used by routers to share information about the best paths to get data from one point to another.

Why it stands out
While other protocols usually only use one path at a time, EIGRP is unique because it can perform Unequal Cost Load Balancing. This means if you have one very fast link and one slightly slower link, EIGRP can be told to use both at the same time to get your data there faster.

The Metric:  How does it choose the best path?
 Unlike RIP (which uses hop count) or OSPF (which uses cost based on bandwidth), EIGRP uses a composite metric. By default, it looks at:
Bandwidth (the slowest link in the path) + Delay (total cumulative latency)

<img width="1250" height="868" alt="image" src="https://github.com/user-attachments/assets/f92f1730-471e-4720-90af-42993513ae86" />
 In this lab, I configured a 4-router topology to ensure seamless connectivity and optimized traffic flow. Here's a breakdown of the workflow:
 


Step-1
 
configuring the hostnames and ip address of all the routers
<img width="1036" height="360" alt="Screenshot 2026-04-29 123244" src="https://github.com/user-attachments/assets/31583a84-6b0b-4948-84d0-fdbd42e65f0c" />

<img width="1207" height="390" alt="image" src="https://github.com/user-attachments/assets/3bf0cff3-2495-47c2-a0e3-43bb8a3ce7e4" />

<img width="1221" height="509" alt="image" src="https://github.com/user-attachments/assets/f7c3d345-ea3f-48d5-9602-2ed2cc7198fb" />

<img width="926" height="433" alt="image" src="https://github.com/user-attachments/assets/b38ac8ed-458d-4623-878e-74078b030169" />

Step-2

configuring the loopback interfaces
<img width="1450" height="852" alt="image" src="https://github.com/user-attachments/assets/d6f84dc9-01e1-41e8-87d2-61d3249728cb" />

<img width="1130" height="729" alt="image" src="https://github.com/user-attachments/assets/baa31829-6398-410a-855b-65be600c572c" />

<img width="1453" height="793" alt="image" src="https://github.com/user-attachments/assets/20a94718-7324-4fb4-b84b-1a396fc34b7b" />

<img width="1457" height="1008" alt="image" src="https://github.com/user-attachments/assets/4ed2465d-6314-40ad-8792-a2b4c4e6a93e" />

Step-3
configuring the eigrp with no auto summary and passive interface on

R1
<img width="1014" height="1278" alt="image" src="https://github.com/user-attachments/assets/75a1c0b6-6de0-4981-96a7-7c5764557a41" />

R2
<img width="1225" height="917" alt="image" src="https://github.com/user-attachments/assets/59897eb4-337d-4222-b9b9-a40b139db448" />

R3
<img width="1082" height="999" alt="image" src="https://github.com/user-attachments/assets/a24cb1ea-997c-4bc6-aa45-4c333fba44d4" />

R4
<img width="1208" height="965" alt="image" src="https://github.com/user-attachments/assets/09c2c1dc-6ecf-4fe0-96e7-43f9ba4ca28d" />

Step-4
In EIGRP, determining the best path and maintaining backup routes relies on four primary concepts. Understanding these is essential for managing how traffic flows through the topology shown in your diagram.

 Key EIGRP Terminology

Reported Distance (RD): Also known as Advertised Distance. This is the metric (cost) that a neighboring router calculates to reach a specific destination. It is what the neighbor "reports" to you.
   
 Feasible Distance (FD): This is the total metric from the local router to the destination. It is calculated by adding the cost of the link to the neighbor to that neighbor's Reported Distance ($FD = Cost\_to\_Neighbor + RD$).
 
 Successor: The neighbor that provides the lowest Feasible Distance to a destination. This is the primary path, and it is the route actually installed in the routing table.
 
 Feasible Successor (FS): A neighbor that acts as a valid backup path. To become a Feasible Successor, a route must meet the Feasibility 
 
 Condition:Feasibility Condition: The neighbor's Reported Distance (RD) must be less than the Feasible Distance (FD) of the current Successor.

 <img width="1301" height="828" alt="image" src="https://github.com/user-attachments/assets/36798027-8e50-4ca1-b8c8-5e43551204df" />

<img width="1189" height="768" alt="image" src="https://github.com/user-attachments/assets/9aea7e7f-9550-439d-b860-43c141c94f6b" />

🔹 Verification:

do show ip protocols: Essential for verifying the AS number, K-values (metric weights), and which interfaces are actively participating.

do show ip eigrp topology: This is where the magic happens! I used this to see the Successors (primary routes) and Feasible Successors (backup routes) for the LAN  network.

🔹 Optimizing with Passive Interfaces: > I configured passive-interface on the LAN-facing GigabitEthernet port and Loopback interfaces. This prevents R4 from sending unnecessary EIGRP Hello packets into the local network where no neighbors exist. It’s a best practice that saves CPU cycles and enhances security by not "advertising" routing protocol traffic to end-user devices.

EIGRP uses two main terms to decide where traffic goes:
Successor: The best, fastest path to a destination (the primary route).
Feasible Successor: A backup path that is guaranteed to be loop-free. If the Successor fails, this one takes over immediately.

🔹 Advanced Feature: Unequal-Cost Load Balancing: One of EIGRP's unique "superpowers" is its ability to perform unequal-cost load balancing. By adjusting the variance multiplier, I was able to tell Router R1 to utilize multiple paths to the destination, even if one link was technically slower than the other.

It’s always satisfying to see a topology come to life and see traffic flowing across optimized paths.
<img width="1252" height="460" alt="image" src="https://github.com/user-attachments/assets/f4e47f0f-0674-461f-874f-9ef5d1f4176b" />
here we can see the we can ping the R1 to pc1

