<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8z3d7b7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8z3d7b7q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-more" /></template>
