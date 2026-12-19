<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u80327bro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u80327bro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-cross-line-bottom" /></template>
