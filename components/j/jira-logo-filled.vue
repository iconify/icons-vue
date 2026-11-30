<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rob046bnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rob046bnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jira-logo-filled" /></template>
