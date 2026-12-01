<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hhvgnab-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hhvgnab-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:search-sparkles" /></template>
