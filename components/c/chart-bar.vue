<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b6-uhvcyz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b6-uhvcyz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chart-bar" /></template>
