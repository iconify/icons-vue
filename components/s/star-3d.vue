<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wvg_ybz5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wvg_ybz5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-3d" /></template>
