<template>
  <v-dialog :value="value" @input="$emit('input', $event)" max-width="500">
    <v-card>
      <v-card-title class="headline">{{ mail?.title }}</v-card-title>
      <v-card-text>
        <v-list>
          <v-list-tile>
            <v-list-tile-avatar>
              <img :src="mail?.avatar">
            </v-list-tile-avatar>
            <v-list-tile-content>
              <v-list-tile-sub-title v-html="mail?.subtitle"></v-list-tile-sub-title>
            </v-list-tile-content>
          </v-list-tile>
        </v-list>
      </v-card-text>
      <v-card-actions>
        <v-spacer></v-spacer>
        <v-btn color="blue darken-1" flat @click="$emit('input', false)">Close</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script>
export default {
  props: {
    value: {
      type: Boolean,
      default: false
    },
    mail: {
      type: Object,
      default: null
    }
  }
}
</script>
