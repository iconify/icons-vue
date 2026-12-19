<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/thgh9kqqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="thgh9kqqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-down-right-s" /></template>
