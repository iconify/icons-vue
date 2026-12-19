<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tiws_1boj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tiws_1boj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-back-slash" /></template>
