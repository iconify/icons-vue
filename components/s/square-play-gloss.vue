<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d5ii7vb5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d5ii7vb5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:square-play-gloss" /></template>
