<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bge_dbbgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bge_dbbgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-md" /></template>
