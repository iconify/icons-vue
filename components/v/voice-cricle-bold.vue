<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sryfs1bbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sryfs1bbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:voice-cricle-bold" /></template>
