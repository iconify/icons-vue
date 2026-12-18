<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mwb06kwsz.css';
import '../../css/m/mg1-p8k2c.css';
import '../../css/p/p57ppx8_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mwb06kwsz"/><path class="mg1-p8k2c"/><path class="p57ppx8_c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:villa" /></template>
