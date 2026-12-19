<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4oi93s0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4oi93s0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrows-line-vert" /></template>
