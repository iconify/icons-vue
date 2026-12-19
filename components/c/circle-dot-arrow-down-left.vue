<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j3lr6ab1a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j3lr6ab1a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-down-left" /></template>
