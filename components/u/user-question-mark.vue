<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8n3lqhks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m8n3lqhks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-question-mark" /></template>
