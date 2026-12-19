<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fy19zpb-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fy19zpb-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses" /></template>
