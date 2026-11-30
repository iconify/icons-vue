<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t470ndb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t470ndb0l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:code-climate-logo" /></template>
