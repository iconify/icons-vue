<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xx_-4acnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xx_-4acnl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-pdf-2" /></template>
