<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/kgboqa7fa.css';
import '../../css/c/c1o5c3bnd.css';
import '../../css/x/xilobvjvl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="kgboqa7fa"/><path class="c1o5c3bnd"/><path class="xilobvjvl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:trend-up-circle" /></template>
