<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxqx89l6a.css';
import '../../css/p/pj8-ov6sc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="4.5" y1="12" y2="12"/><line x1="10" x2="14" y1="12" y2="12"/><line x1="19.5" x2="21" y1="12" y2="12"/><rect class="hxqx89l6a"/><rect class="pj8-ov6sc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:object-align-middle" /></template>
