<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f7ijzeb5c.css';
import '../../css/q/q37zuq50n.css';
import '../../css/h/h-ilxeb0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="2.75" x2="21.25" y1="3.5" y2="8.5"/><path class="f7ijzeb5c"/><line x1="10" x2="10" y1="5.5" y2="7.75"/><circle class="q37zuq50n"/><path class="h-ilxeb0k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:zipline" /></template>
