<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w9hmsn6yf.css';
import '../../css/n/nm4is61gg.css';
import '../../css/z/z3c71dbbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w9hmsn6yf"/><path class="nm4is61gg"/><path class="w9hmsn6yf"/><path class="z3c71dbbg"/><path class="nm4is61gg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:library-big-duotone" /></template>
