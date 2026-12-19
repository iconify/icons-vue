<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/he800zu4y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="he800zu4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ai-token-2" /></template>
