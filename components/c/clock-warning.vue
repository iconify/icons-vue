<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rexyu6jiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="rexyu6jiz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-warning" /></template>
