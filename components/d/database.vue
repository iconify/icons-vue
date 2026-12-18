<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml4qd000w.css';
import '../../css/q/qx1wfik7a.css';
import '../../css/d/dh384ibwi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ml4qd000w"/><path class="qx1wfik7a"/><path class="dh384ibwi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:database" /></template>
