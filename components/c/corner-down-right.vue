<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g64j7mb1l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g64j7mb1l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-down-right" /></template>
