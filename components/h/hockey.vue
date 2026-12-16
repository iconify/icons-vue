<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zmp_dccch.css';
import '../../css/s/sya2z09zf.css';
import '../../css/p/prw1dnynf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zmp_dccch"/><ellipse class="sya2z09zf wm-a"/><path class="prw1dnynf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hockey" /></template>
