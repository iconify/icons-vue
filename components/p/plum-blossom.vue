<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d4b28p-zy.css';
import '../../css/r/r-vpihwjv.css';
import '../../css/b/b_y6u2zee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d4b28p-zy wm-k"/><path class="r-vpihwjv"/><circle class="b_y6u2zee wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:plum-blossom" /></template>
