<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f09-h-bcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f09-h-bcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:highlight-filled" /></template>
