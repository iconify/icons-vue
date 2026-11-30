<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yy0lb2imy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yy0lb2imy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:headless-ui-logo" /></template>
