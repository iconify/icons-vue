<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/brosrgh4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="brosrgh4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gameboy-bold" /></template>
