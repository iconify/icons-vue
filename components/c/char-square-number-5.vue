<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c0-ys9bbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0-ys9bbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-5" /></template>
