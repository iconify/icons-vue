<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ng84hrttk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ng84hrttk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-big-down" /></template>
