<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fu25_wjie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fu25_wjie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:input-ai" /></template>
