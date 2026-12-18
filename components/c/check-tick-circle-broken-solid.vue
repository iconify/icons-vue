<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rwfuhqbwn.css';
import '../../css/v/vlrowcc1f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rwfuhqbwn"/><path class="vlrowcc1f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-circle-broken-solid" /></template>
