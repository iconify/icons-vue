<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nhn5hubnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nhn5hubnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-ai-2" /></template>
