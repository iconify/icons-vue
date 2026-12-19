<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uf2ff6bwg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uf2ff6bwg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-right" /></template>
