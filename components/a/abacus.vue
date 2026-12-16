<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/g/gmbze3rcp.css';
import '../../css/m/mhv-0b0sx.css';
import '../../css/f/f-5slrbky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="gmbze3rcp wm-shadow"/><path class="mhv-0b0sx wm-shadow"/><path class="f-5slrbky"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:abacus" /></template>
