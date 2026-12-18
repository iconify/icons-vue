<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dmzu3ubtm.css';
import '../../css/h/h4aw1l6pr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dmzu3ubtm"/><path class="h4aw1l6pr"/><line x1="3.5" x2="20.5" y1="3.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wifi-off" /></template>
