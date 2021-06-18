User Model
Profile Model

SlotInfo -
{date, DoW, startTime, endTime, isActive, maxCapacity, bookedCapacity, Fees, sessionID, serviceType =[Buyer or Seller or multiSeller]}

-------------------------------------------------------------------

Calender Model -
userID, month, {slots: [ slotsinfos]}

-------------------------------------------------------------------

Session Model -
sessionID, HostUserIDs =[], participantsUserID =[], slotInfo

-------------------------------------------------------------------

Payment Model --
payID, sessionID, eventType <>, seller=[], buyers=[], payments = {timestamp, paymentStatus, TxDetails}

eventType = <SessionScheduled, SessionDone, Cancelled, Rescheduled, PaymentSettled, DisputeRaised, DisputeResolved> //money is actually transferred in case of SessionScheduled, SessionDone, Cancelled.

TxDetails = {B1:-x, S1: 0, escrow:+x, penalty: 0}  //JSON of payment transferred.

paymentStatus = <Settled, Escrow, Reverted, RevertedWithPenalty>
  
--------------------------------------------------------

EventsStorage --
sessionID, EventTypes, timestamp, 

---------------------------------------------------------



