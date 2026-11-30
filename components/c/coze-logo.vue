<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/szcbegb9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="szcbegb9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coze-logo" /></template>
