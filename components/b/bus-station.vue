<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fiskd90vp.css';
import '../../css/j/j1e9bv-lb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fiskd90vp"/><line x1="4.5" x2="4.5" y1="7.5" y2="20.5"/><line x1="19.5" x2="19.5" y1="7.5" y2="20.5"/><rect class="j1e9bv-lb"/><line x1="8" x2="16" y1="13.5" y2="13.5"/><line x1="10" x2="10" y1="18" y2="20.5"/><line x1="14" x2="14" y1="18" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bus-station" /></template>
