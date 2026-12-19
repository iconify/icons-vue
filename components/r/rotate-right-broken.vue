<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kbcxhobmf.css';
import '../../css/i/i608u_blj.css';
import '../../css/f/fdt-obbsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kbcxhobmf"/><path class="i608u_blj"/><path class="fdt-obbsa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:rotate-right-broken" /></template>
