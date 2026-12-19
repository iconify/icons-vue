<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g5w9pf8li.css';
import '../../css/o/o_3_z3j8n.css';
import '../../css/u/uhylgybmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g5w9pf8li"/><path class="o_3_z3j8n"/><path class="uhylgybmb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-circle-broken" /></template>
