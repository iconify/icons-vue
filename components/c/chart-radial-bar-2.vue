<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bhu35ubha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bhu35ubha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-radial-bar-2" /></template>
