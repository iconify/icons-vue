<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i9y390bvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i9y390bvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:medal-first" /></template>
