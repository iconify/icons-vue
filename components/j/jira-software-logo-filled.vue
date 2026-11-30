<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q0fs4rpdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q0fs4rpdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jira-software-logo-filled" /></template>
