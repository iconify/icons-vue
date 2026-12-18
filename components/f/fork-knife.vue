<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d1qq7mbty.css';
import '../../css/t/tm4wlccsq.css';
import '../../css/m/mhvse0kbq.css';
import '../../css/o/o3gdhsofk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d1qq7mbty"/><path class="tm4wlccsq"/><path class="mhvse0kbq"/><path class="o3gdhsofk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:fork-knife" /></template>
