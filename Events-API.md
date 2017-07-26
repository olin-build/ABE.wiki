## Endpoints

### abe.olin.build/events/

| HTTP Method | Action |
| ----------- | ------ |
| GET | retrieve all events |
| POST | create new event |

### abe.olin.build/events/24

| HTTP Method | Action |
| ----------- | ------ |
| GET | retrieve event or sub event with id 24 |
| PUT | update event or sub event with id 24 |
| DELETE | delete event, sub_event, or "dummy" event with id 24 |

### abe.olin.build/events/24/datetime1

| HTTP Method | Action |
| ----------- | ------ |
| GET | retrieve "dummy" event information with parent event id 24 and start datetime1 |
| DELETE | delete event id 24 or change delete to be True for sub event with rec_id datetime1|
