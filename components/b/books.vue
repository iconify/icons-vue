<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r59-xgx8f.css';
import '../../css/w/wz9pili3z.css';
import '../../css/a/amq41nbpz.css';
import '../../css/o/ortsjd3gz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r59-xgx8f"/><rect class="wz9pili3z"/><path class="amq41nbpz"/><line x1="3" x2="7.5" y1="7.5" y2="7.5"/><line x1="3" x2="7.5" y1="17" y2="17"/><line x1="7.5" x2="12" y1="10" y2="10"/><path class="ortsjd3gz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:books" /></template>
