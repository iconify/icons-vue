<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pd8wmlbhv.css';
import '../../css/l/l8ow0k_az.css';
import '../../css/l/l8igiv9ps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pd8wmlbhv"/><path class="l8ow0k_az"/><path class="l8igiv9ps"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-expired-twotone" /></template>
