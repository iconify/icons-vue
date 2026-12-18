<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w0coyybho.css';
import '../../css/w/wb9gh46nj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w0coyybho"/><path class="wb9gh46nj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-arrow-download-duo-solid" /></template>
