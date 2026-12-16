<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-i-m4b4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-i-m4b4l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-key-gloss" /></template>
