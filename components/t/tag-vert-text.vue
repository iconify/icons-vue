<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a63hbibvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a63hbibvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tag-vert-text" /></template>
