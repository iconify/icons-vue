<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/it7212d7q.css';
import '../../css/s/snot24blj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="it7212d7q"/><path class="snot24blj"/><line x1="17.62" x2="19.25" y1="12.04" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:masquerade-mask" /></template>
