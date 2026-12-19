<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bm_vjbcvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bm_vjbcvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-horiz-start" /></template>
