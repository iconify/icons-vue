<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/s/sm-3l3bqg.css';
import '../../css/k/k27ftnbdp.css';
import '../../css/c/c6j_asbxv.css';
import '../../css/g/gr7d5sbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="sm-3l3bqg"/><path class="k27ftnbdp"/><path class="c6j_asbxv"/><path class="gr7d5sbmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tangent-duotone" /></template>
