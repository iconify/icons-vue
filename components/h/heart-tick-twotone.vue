<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/krmq4qhxe.css';
import '../../css/b/bfvya0bpg.css';
import '../../css/a/ate350gsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="krmq4qhxe"/><path class="bfvya0bpg"/><path class="ate350gsr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:heart-tick-twotone" /></template>
