<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dsretvbwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dsretvbwo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-terminal-ai" /></template>
