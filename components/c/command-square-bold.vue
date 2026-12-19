<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n7z8r90pf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n7z8r90pf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:command-square-bold" /></template>
