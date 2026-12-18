<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/smgd-7oes.css';
import '../../css/h/heezhjoxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="smgd-7oes"/><path class="heezhjoxz"/><line x1="3" x2="7" y1="19.5" y2="19.5"/><line x1="10.5" x2="13.5" y1="19.5" y2="19.5"/><line x1="17" x2="21" y1="19.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chapters" /></template>
