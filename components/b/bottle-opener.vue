<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sizf0-fdn.css';
import '../../css/u/ucg1btbtq.css';
import '../../css/g/gbru2cc8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sizf0-fdn"/><path class="ucg1btbtq"/><circle class="gbru2cc8v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bottle-opener" /></template>
