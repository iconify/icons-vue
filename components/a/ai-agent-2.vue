<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6_uv0vgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6_uv0vgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ai-agent-2" /></template>
