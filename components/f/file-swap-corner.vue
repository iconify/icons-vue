<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/btr31tbaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="btr31tbaa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-swap-corner" /></template>
