<template>
  <div id="calendar">
    <!-- detail event -->
    <v-dialog
      v-model="dialog"
      max-width="340">
      <v-card v-if="selectedEvent">
        <v-card-title class="headline">{{ selectedEvent.title }}</v-card-title>

        <v-card-text>
          Event Start At: {{ selectedEvent.start }}
        </v-card-text>
        <v-card-text>
          Event End At: {{ selectedEvent.end }}
        </v-card-text>

        <v-card-actions>
          <v-spacer></v-spacer>

          <v-btn
            color="green darken-1"
            flat="flat"
            @click="dialog = false">
            Okey
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <!-- creating new event -->
    <v-dialog
      v-model="dialogCreateEvent"
      max-width="525">
      <v-card v-if="dialogCreateEvent">
        <v-card-title class="headline">{{ $t('calendarCreateEventOn') }} {{ createEventDate.toLocaleDateString() }} ?</v-card-title>

        <v-card-text>
          <v-text-field
            v-model="newEventTitle"
            label="Title"
            hint="Type event title" />
        </v-card-text>

        <v-card-text>
          <v-radio-group v-model="selectedEventClass" row>
            <v-radio
              label="Default"
              color="blue"
              value=""/>
            <v-radio
              label="Caution"
              color="red"
              value="event-item-caution"/>
            <v-radio
              label="Meeting"
              color="green"
              value="event-item-meeting"/>
            <v-radio
              label="Warning"
              color="yellow"
              value="event-item-warning"/>
            <v-radio
              label="Trip"
              color="purple"
              value="event-item-trip"/>
          </v-radio-group>
        </v-card-text>

        <v-card-actions>
          <v-spacer></v-spacer>

          <v-btn
            color="green darken-1"
            flat="flat"
            @click="closeCreateDialog()">
            Disagree
          </v-btn>

          <v-btn
            color="green darken-1"
            flat="flat"
            @click="createEvent()">
            Agree
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <full-calendar
      :events="events"
      locale="en"
      @eventClick="eventClick($event)"
      @dayClick="dayClick($event)"/>
  </div>
</template>

<script>
export default {
  data() {
    var d = new Date();
    var y = d.getFullYear();
    var m = String(d.getMonth() + 1).padStart(2, '0');

    return {
      dialog: false,
      dialogCreateEvent: false,
      newEventTitle: '',
      createEventDate: null,
      selectedEventClass: '',
      selectedEvent: null,
      events: [
        {
          title : 'Test',
          start : `${y}-${m}-01`,
          end : `${y}-${m}-03`,
          cssClass : 'event-item-caution',
        },
        {
          title : 'Meeting',
          start : `${y}-${m}-05`,
          end : `${y}-${m}-07`,
          cssClass : 'event-item-trip'
        },
        {
          title : 'Europe Trip',
          start : `${y}-${m}-03`,
          end : `${y}-${m}-07`,
          cssClass : 'event-item-warning'
        },
        {
          title : 'Event',
          start : `${y}-${m}-12`,
          cssClass : 'event-item-meeting'
        },
        {
          title : 'Event',
          start : `${y}-${m}-16`,
          cssClass : 'event-item-meeting'
        },
        {
          title : 'Europe Trip',
          start : `${y}-${m}-20`,
          end : `${y}-${m}-23`,
          cssClass : 'event-item-caution'
        },

        {
          title : 'Test',
          start : `${y}-${m}-05`,
          cssClass : 'event-item-caution'
        },
        {
          title : 'Test',
          start : `${y}-${m}-27`,
          end : `${y}-${m}-28`,
          cssClass : 'event-item-meeting'
        },
        {
          title : 'Test',
          start : `${y}-${m}-17`,
          end : `${y}-${m}-19`,
          cssClass : 'event-item-trip'
        },
        {
          title : 'Event example',
          start : `${y}-${m}-08`,
          cssClass : 'event-item-meeting'
        },
        {
          title : 'Event example',
          start : `${y}-${m}-16`,
          cssClass : 'event-item-meeting'
        }
      ]
    }
  },

  methods: {
    formatDate(date) {
      const d = new Date(date);
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    },

    eventClick($event) {
      const vm = this;

      vm.dialog = true;

      vm.selectedEvent = $event;
    },

    dayClick($event) {
      const vm = this;

      vm.createEventDate = $event;
      vm.dialogCreateEvent = true;
    },

    closeCreateDialog() {
      const vm = this;

      vm.newEventTitle = '';
      vm.selectedEventClass = '';
      vm.dialogCreateEvent = false;

      vm.$nextTick(() => {
        vm.createEventDate = null;
      });
    },

    createEvent() {
      const vm = this;

      vm.events.push({
        title: vm.newEventTitle || vm.$t('calendarUntitledEvent'),
        start: vm.formatDate(vm.createEventDate),
        cssClass: vm.selectedEventClass || ''
      });

      vm.closeCreateDialog();
    }
  }
}
</script>

<style>
  #calendar {
    height: 100%;
  }

  .prev-month {
    font-size: 20px !important;
    font-weight: bold;
  }

  .next-month {
    font-size: 20px !important;
    font-weight: bold;
  }

  .event-item {
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif !important;
    font-size: 14px !important;
  }

  .event-item-caution {
    background-color: #e89a9a !important;
  }

  .event-item-warning {
    background-color: #ffffa5 !important;
  }

  .event-item-meeting {
    background-color: #71d48e !important;
  }

  .event-item-trip {
    background-color: #8d78e6 !important;
  }

</style>
