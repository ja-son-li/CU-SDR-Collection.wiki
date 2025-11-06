



In calculatePseudoranges
% At first time of fix, local time is initialized by transmitTime and 
% settings.startOffset
if (localTime == inf)
    % maxTime   = max(transmitTime(channelList));
    maxTime   = median(transmitTime(channelList));

    localTime = maxTime + settings.startOffset/1000;  
end