<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bxk58dnta.css';
import '../../css/r/rt88grbya.css';
import '../../css/n/nywlbtbtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bxk58dnta"/><rect class="rt88grbya"/><path class="nywlbtbtv"/><line x1="12" x2="12" y1="11.75" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:battery-backup" /></template>
