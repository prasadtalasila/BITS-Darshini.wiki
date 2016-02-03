

Notes from   
####Design Principles of Packet Parsers####
1. Separate parse graph and header extraction. It may be better to implement these two in different threads.
2. It is preferable to perform all header extraction in one thread. Theoretically, it is possible to pipeline parse graph implementation with threads, but we have to be careful about the synchronization costs.
3. Programmable parser is a better choice for implementation on Java platform. Refer to Algos 1-2; Figs 4,7-8 of the paper for details on programmable parsers.
4. Since we are implementing the software on 64-bit platforms, it is better to choose chunk size in header parser to be 64-bits.
5. We are trying to implement non-streaming parser. So Kangaroo parsing system works as a better reference for implementation.

#####References#####
1. Bosshart, P., Daly, D., Gibb, G., Izzard, M., McKeown, N., Rexford, J., Schlesinger, C., Talayco, D., Vahdat, A., Varghese, G. and Walker, D., 2014. P4: Programming protocol-independent packet processors. ACM SIGCOMM Computer Communication Review, 44(3), pp.87-95.
2. Gibb, G., Varghese, G., Horowitz, M. and McKeown, N., 2013, October. Design principles for packet parsers. In Architectures for Networking and Communications Systems (ANCS), 2013 ACM/IEEE Symposium on (pp. 13-24). IEEE.
3. 