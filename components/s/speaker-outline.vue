<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rz6ww46am.css';
import '../../css/h/hyuabf6xb.css';
import '../../css/t/tamzdhb8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rz6ww46am"/><path class="hyuabf6xb"/><path class="tamzdhb8j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speaker-outline" /></template>
