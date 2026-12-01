<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wzni0_b3v.css';
import '../../css/o/o85snv03z.css';
import '../../css/t/tuyos5bni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wzni0_b3v"/><path class="o85snv03z"/><path class="tuyos5bni"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:e-passport-filled" /></template>
