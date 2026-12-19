<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ojvoksbvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ojvoksbvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-music-pencil-simple" /></template>
