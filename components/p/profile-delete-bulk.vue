<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hv94wbb5d.css';
import '../../css/e/ec77_0yom.css';
import '../../css/w/w23e68btw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hv94wbb5d"/><path class="ec77_0yom"/><path class="w23e68btw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-delete-bulk" /></template>
