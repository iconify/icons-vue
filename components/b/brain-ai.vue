<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nul-4f5en.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nul-4f5en"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brain-ai" /></template>
