<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/au-8mhawu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="au-8mhawu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ai-off" /></template>
