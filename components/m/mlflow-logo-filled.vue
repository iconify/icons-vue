<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2zpldb4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2zpldb4e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mlflow-logo-filled" /></template>
