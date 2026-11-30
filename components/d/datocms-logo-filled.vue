<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrbckab8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrbckab8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:datocms-logo-filled" /></template>
