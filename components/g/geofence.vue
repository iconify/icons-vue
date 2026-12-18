<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/j96_6vbqv.css';
import '../../css/j/jhgk0ib4y.css';
import '../../css/j/jijhcl4bm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j96_6vbqv"/><circle class="jhgk0ib4y"/><path class="jijhcl4bm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:geofence" /></template>
