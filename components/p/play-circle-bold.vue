<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xl93-fbwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xl93-fbwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:play-circle-bold" /></template>
