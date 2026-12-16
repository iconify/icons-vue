<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt8va1b9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt8va1b9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:panel-right-dashed" /></template>
