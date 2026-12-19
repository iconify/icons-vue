<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yovzt4zkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yovzt4zkt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-vert-cl" /></template>
