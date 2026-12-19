<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-fahiexr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-fahiexr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-down-l" /></template>
