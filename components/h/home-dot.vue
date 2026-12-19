<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ly_b-e0gb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ly_b-e0gb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-dot" /></template>
