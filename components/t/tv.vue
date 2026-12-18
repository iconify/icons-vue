<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d834ud7jv.css';
import '../../css/w/w_jznn4wg.css';
import '../../css/l/lee10kbzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d834ud7jv"/><path class="w_jznn4wg"/><path class="lee10kbzc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tv" /></template>
