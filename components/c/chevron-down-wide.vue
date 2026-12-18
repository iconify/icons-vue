<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4u66hiyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4u66hiyi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-down-wide" /></template>
