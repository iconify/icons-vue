<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xydhfxwyq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xydhfxwyq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-square-overlap-4" /></template>
