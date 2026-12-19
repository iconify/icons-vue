<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/h/hv94wbb5d.css';
import '../../css/o/ocp1bobua.css';
import '../../css/w/wx6bmbblq.css';
import '../../css/q/qh9z1-g-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="hv94wbb5d"/><path class="ocp1bobua"/></g><path class="wx6bmbblq"/><path class="qh9z1-g-d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-duotone" /></template>
