# 3D-Motion-Planning-with-A-Weighted-A-and-Dynamic-Replanning
UCSD ECE 276B

Implemented a search-based motion planner for 3D point-robot navigation in bounded environments with rectangular obstacles. The planner discretizes the workspace into a 26-connected 3D grid and uses A* search with continuous line-segment collision checking against axis-aligned bounding boxes. For dynamic-goal environments, I improved replanning speed using Weighted A*, direct-connection shortcuts, and an edge-validity cache that reuses collision-checking results across repeated planning queries. The final planner generated collision-free paths in all benchmark environments and satisfied dynamic replanning timing constraints.
