<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j75uc1b6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j75uc1b6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-ai-2" /></template>
