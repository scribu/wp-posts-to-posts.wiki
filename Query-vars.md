The P2P_Connection_Type class doesn't query the database directly. Instead, it passes custom query vars to WP_Query, which are then handled by the P2P_Query class:

### [[Basic usage]]
* connected
* connected_to
* connected_from

### [[Connection information]]
* connected_meta

### [[Connection ordering]]
* connected_orderby
* connected_order
* connected_order_num
