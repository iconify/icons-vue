<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5mq95bha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5mq95bha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coze-logo-filled" /></template>
