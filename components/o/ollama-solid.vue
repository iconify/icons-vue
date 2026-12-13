<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pv2i3589l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pv2i3589l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:ollama-solid" /></template>
