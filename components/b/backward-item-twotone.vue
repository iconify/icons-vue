<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xl8yw1b3p.css';
import '../../css/n/n4kvwgnll.css';
import '../../css/c/cxv88q8eh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xl8yw1b3p"/><path class="n4kvwgnll"/><path class="cxv88q8eh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-item-twotone" /></template>
