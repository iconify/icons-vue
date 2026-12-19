<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0d5a70fb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0d5a70fb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-ai-3" /></template>
