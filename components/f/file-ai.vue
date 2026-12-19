<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmi04vaji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmi04vaji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-ai" /></template>
