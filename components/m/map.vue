<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/x582_z7vu.css';
import '../../css/a/a52_jcbbd.css';
import '../../css/k/kl5reubcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="x582_z7vu"/><path class="a52_jcbbd"/><path class="kl5reubcc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:map" /></template>
