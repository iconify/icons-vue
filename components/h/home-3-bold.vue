<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jlsu53bdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jlsu53bdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-3-bold" /></template>
