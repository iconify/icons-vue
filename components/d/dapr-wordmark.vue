<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vgqh9qb9o.css';
import '../../css/z/zie2xgb9x.css';
import '../../css/i/i5i7qukic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vgqh9qb9o"/><path class="zie2xgb9x"/><path class="i5i7qukic"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:dapr-wordmark" /></template>
