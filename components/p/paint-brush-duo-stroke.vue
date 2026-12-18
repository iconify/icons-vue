<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pc2swzbxe.css';
import '../../css/w/w30ggbbew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pc2swzbxe"/><path class="w30ggbbew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:paint-brush-duo-stroke" /></template>
