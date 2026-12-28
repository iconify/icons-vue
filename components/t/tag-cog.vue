<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/r/r52xgekfj.css';
import '../../css/t/t239twg4w.css';
import '../../css/l/le5satbnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="r52xgekfj"/><circle class="t239twg4w"/><circle class="le5satbnh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:tag-cog" /></template>
