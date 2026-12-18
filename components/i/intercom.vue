<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/voii_obio.css';
import '../../css/o/owio6qjcn.css';
import '../../css/p/phu59ildd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="voii_obio"/><rect class="owio6qjcn"/><line x1="9.5" x2="14.5" y1="14.5" y2="14.5"/><circle class="phu59ildd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:intercom" /></template>
