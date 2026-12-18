<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i9dx5hbpg.css';
import '../../css/s/syk0jcbjv.css';
import '../../css/l/lpnl7_bii.css';
import '../../css/m/m-kd5tawo.css';
import '../../css/t/t4i0cybju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="i9dx5hbpg"/><circle class="syk0jcbjv"/><path class="lpnl7_bii"/><rect class="m-kd5tawo"/><circle class="t4i0cybju"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gimbal" /></template>
