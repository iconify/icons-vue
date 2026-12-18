<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/exkayhmun.css';
import '../../css/z/zwmrx-bur.css';
import '../../css/r/rr1ot8rrq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="exkayhmun"/><rect class="zwmrx-bur"/><path class="rr1ot8rrq"/><line x1="12.5" x2="18" y1="6.75" y2="6.75"/><line x1="12.5" x2="16" y1="17.25" y2="17.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:code-notebook" /></template>
