<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w91odab3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w91odab3m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:zap" /></template>
