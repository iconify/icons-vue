<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8gj4-bgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8gj4-bgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-close" /></template>
