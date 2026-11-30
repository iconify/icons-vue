<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tt19l1bbw.css';
import '../../css/o/ob790gbsh.css';
import '../../css/u/u4c6psz-v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tt19l1bbw"/><path class="ob790gbsh"/><path class="u4c6psz-v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:paint-roller" /></template>
