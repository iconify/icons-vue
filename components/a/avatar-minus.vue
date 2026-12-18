<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xgsljg3me.css';
import '../../css/v/v07dtbcnt.css';
import '../../css/b/bpdk1ibgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xgsljg3me"/><path class="v07dtbcnt"/><path class="bpdk1ibgf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:avatar-minus" /></template>
