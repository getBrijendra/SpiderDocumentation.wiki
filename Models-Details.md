User Model
Profile Model

SlotInfo -
{date, DoW, startTime, endTime, isActive, maxCapacity, bookedCapacity, Fees, sessionID, serviceType =[Buyer or Seller or multiSeller]}

Calender Model -
userID, month, {slots: [ slotsinfos]}


Session Model -
sessionID, HostUserIDs =[], particpantsUserID =[], slotInfo
