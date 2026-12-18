<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dd7no8bwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dd7no8bwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-left-small" /></template>
