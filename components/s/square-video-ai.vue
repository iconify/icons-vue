<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmu9zkb-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmu9zkb-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-video-ai" /></template>
