<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c22ocachi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c22ocachi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-code-ai" /></template>
