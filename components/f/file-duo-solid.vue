<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dds1yxboi.css';
import '../../css/u/uiuvwbb-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dds1yxboi"/><path class="uiuvwbb-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-duo-solid" /></template>
