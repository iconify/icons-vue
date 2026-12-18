<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/j-vu-xbht.css';
import '../../css/v/vlyo7bcpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j-vu-xbht"/><line x1="3" x2="21" y1="10.5" y2="10.5"/><circle class="vlyo7bcpg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cheese" /></template>
