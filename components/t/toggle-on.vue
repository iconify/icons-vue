<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l15s3kb_w.css';
import '../../css/j/j1cf41bzj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l15s3kb_w"/><path class="j1cf41bzj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:toggle-on" /></template>
