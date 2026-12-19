<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j1p1etb8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j1p1etb8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:two-hearts" /></template>
