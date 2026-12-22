<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usp-d32lq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usp-d32lq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rectangle-horizontal-filled" /></template>
