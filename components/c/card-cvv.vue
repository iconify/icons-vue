<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy28wzbkg.css';
import '../../css/g/g-azbrcmq.css';
import '../../css/f/fw7cgjhhx.css';
import '../../css/x/x87qmuzuh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gy28wzbkg"/><line x1="2.5" x2="21.5" y1="8.25" y2="8.25"/><line x1="2.5" x2="21.5" y1="11.75" y2="11.75"/><line x1="5.5" x2="8" y1="15.5" y2="15.5"/><circle class="g-azbrcmq"/><circle class="fw7cgjhhx"/><circle class="x87qmuzuh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:card-cvv" /></template>
