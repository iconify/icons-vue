<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dndyxlb_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dndyxlb_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplet-dollar" /></template>
