<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o9j0d4xbo.css';
import '../../css/r/rebdgbcjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o9j0d4xbo"/><line x1="5" x2="19" y1="7.5" y2="7.5"/><line x1="5" x2="19" y1="16.5" y2="16.5"/><path class="rebdgbcjh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oil-barrel" /></template>
