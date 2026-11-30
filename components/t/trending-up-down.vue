<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/q2q0_732a.css';
import '../../css/b/bna6l9bqv.css';
import '../../css/d/ddhkhq0ec.css';
import '../../css/r/rmrb0ibeg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="q2q0_732a"/><path class="bna6l9bqv"/><path class="ddhkhq0ec"/><path class="rmrb0ibeg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:trending-up-down" /></template>
