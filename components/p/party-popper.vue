<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x3rndhn6h.css';
import '../../css/u/uu5ni6bsi.css';
import '../../css/t/tru59ob9u.css';
import '../../css/p/pfwztuqce.css';
import '../../css/y/ym1xqwsbn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x3rndhn6h"/><path class="uu5ni6bsi"/><line x1="16.5" x2="19.5" y1="10" y2="8.5"/><circle class="tru59ob9u"/><circle class="pfwztuqce"/><circle class="ym1xqwsbn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:party-popper" /></template>
