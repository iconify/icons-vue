<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rplulnbjg.css';
import '../../css/l/llp66obyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rplulnbjg"/><line x1="3" x2="16" y1="12.5" y2="12.5"/><path class="llp66obyn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:window-restore" /></template>
