<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zu01cacip.css';
import '../../css/g/g-ypaccbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zu01cacip"/><line x1="12" x2="12" y1="10.5" y2="3.5"/><path class="g-ypaccbx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:outbox-alert" /></template>
