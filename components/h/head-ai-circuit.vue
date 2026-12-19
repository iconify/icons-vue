<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hz2szvgua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hz2szvgua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:head-ai-circuit" /></template>
