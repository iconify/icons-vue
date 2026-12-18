<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fdd7q9_qb.css';
import '../../css/n/nj5_1jday.css';
import '../../css/n/nrqhey-8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fdd7q9_qb"/><path class="nj5_1jday"/><path class="nrqhey-8k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:location-pin-off" /></template>
