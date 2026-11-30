<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rv5nrvbyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rv5nrvbyi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jira-logo" /></template>
