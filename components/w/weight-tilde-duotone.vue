<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rl_p2s3kc.css';
import '../../css/c/cg23_2b5x.css';
import '../../css/p/pkbag3bdl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rl_p2s3kc"/><path class="cg23_2b5x"/><path class="rl_p2s3kc"/><path class="pkbag3bdl"/><path class="cg23_2b5x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:weight-tilde-duotone" /></template>
