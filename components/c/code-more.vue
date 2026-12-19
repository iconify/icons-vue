<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qle0b7b4y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qle0b7b4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:code-more" /></template>
