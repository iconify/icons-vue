<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-is4i0xy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-is4i0xy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pretzel-solid" /></template>
