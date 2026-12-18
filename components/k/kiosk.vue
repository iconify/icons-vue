<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s31wnlbja.css';
import '../../css/s/shwrp3b0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s31wnlbja"/><path class="shwrp3b0k"/><line x1="6.5" x2="17.5" y1="20.5" y2="20.5"/><line x1="8.5" x2="15.5" y1="7" y2="7"/><line x1="8.5" x2="12.5" y1="10" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kiosk" /></template>
