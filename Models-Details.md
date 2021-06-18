User Model
Profile Model

SlotInfo -
{date, DoW, startTime, endTime, isActive, maxCapacity, bookedCapacity, sessionID, serviceType =[Buyer or Seller or JointEvent]}

Calender Model -
userID, month, {slots: [ slotsinfos]}


Session Model -
sessionID, HostUserIDs =[], particpantsUserID =[], slotInfo
