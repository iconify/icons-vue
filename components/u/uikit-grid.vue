<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xto0vpquz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xto0vpquz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-grid" /></template>
