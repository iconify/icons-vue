<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lcgkaac9w.css';
import '../../css/k/kv915tb6j.css';
import '../../css/t/t4mn2jbsa.css';
import '../../css/r/rqdbhfbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lcgkaac9w"/><line x1="12" x2="12" y1="9" y2="11.5"/><path class="kv915tb6j"/><circle class="t4mn2jbsa"/><circle class="rqdbhfbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:decision-tree" /></template>
