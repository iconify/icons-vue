<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/twq7ibcna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="twq7ibcna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-ai-2" /></template>
