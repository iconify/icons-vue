<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kdgcaj--q.css';
import '../../css/y/ybzgufb4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kdgcaj--q"/><path class="ybzgufb4c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:send-plane-horizontal-contrast" /></template>
