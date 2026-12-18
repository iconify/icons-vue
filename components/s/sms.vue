<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h-ewlnbqg.css';
import '../../css/l/l2yo6hb1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h-ewlnbqg"/><line x1="7.25" x2="9.75" y1="18" y2="18"/><path class="l2yo6hb1n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sms" /></template>
