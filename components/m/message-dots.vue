<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di7z9elbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="di7z9elbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:message-dots" /></template>
