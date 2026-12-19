<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c18_b2jip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c18_b2jip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-pulse" /></template>
