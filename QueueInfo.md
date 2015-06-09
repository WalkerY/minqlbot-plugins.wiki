
<WalkerXX> its in development, so it's not fully configurable via config file yet
<WalkerXX> but defaults are ok imo
<WalkerXX> zelda, important thing to understand is that players in queue are the 'waiting players'
<WalkerXX> they don't need to be on spec
<WalkerXX> for them to get out of the queue they need to play 4 minutes (default constant in file)
<WalkerXX> also, they are not deleted from queue if they leave server and comebac
<WalkerXX> they have 'reservation' for 4 minutes
<WalkerXX> which can be changed in file as well
<WalkerXX> those that left and still in queue are marked black, those that are in teams but havent played for 4 minutes are in green
<WalkerXX> also there is a * symbol by their waiting time