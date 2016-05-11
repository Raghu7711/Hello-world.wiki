# Naming the components on the current agent. 
TwitterAgent.sources = Twitter 
TwitterAgent.channels = FileChannel 
TwitterAgent.sinks = HDFS
  
# Describing/Configuring the source 
TwitterAgent.sources.Twitter.type = org.apache.flume.source.twitter.TwitterSource
TwitterAgent.sources.Twitter.consumerKey = hcrctjLjCZSNU4ktjDhv9Ihou
TwitterAgent.sources.Twitter.consumerSecret = hc7fFyMXALD0gMpsfG7s4VW0VP1rCfdR3wHH2KpZyhzPmluYVK 
TwitterAgent.sources.Twitter.accessToken = 434147877-cA70q1OXId8ZmfilrOUk9XA32A0MyNEJdgI1VUGw 
TwitterAgent.sources.Twitter.accessTokenSecret = fHuglJI9PFPNfdk2Dt5nf8AdIb5wWuvZHqJUNWhEcrzb2 
TwitterAgent.sources.Twitter.keywords = Gixxer
  
# Describing/Configuring the sink 
TwitterAgent.sinks.HDFS.type = hdfs 
TwitterAgent.sinks.HDFS.hdfs.path = hdfs://hostname/user/flume/Twitter/
TwitterAgent.sinks.HDFS.hdfs.fileType = DataStream 
TwitterAgent.sinks.HDFS.hdfs.writeFormat = Text 
TwitterAgent.sinks.HDFS.hdfs.batchSize = 1000
TwitterAgent.sinks.HDFS.hdfs.rollSize = 0 
TwitterAgent.sinks.HDFS.hdfs.rollCount = 10000
 
# Describing/Configuring the channel 
TwitterAgent.channels.FileChannel.type = file 
TwitterAgent.channels.FileChannel.capacity = 10000
TwitterAgent.channels.FileChannel.transactionCapacity = 10000
TwitterAgent.channels.FileChannel.dataDirs=/var/log/flume/data/

# Binding the source and sink to the channel 
TwitterAgent.sinks.HDFS.channel = FileChannel
TwitterAgent.sources.Twitter.channels = FileChannel