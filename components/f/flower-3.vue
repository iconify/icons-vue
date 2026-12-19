<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xp1tmlx7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xp1tmlx7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flower-3" /></template>
