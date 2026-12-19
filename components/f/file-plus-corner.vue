<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m5954g-hr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m5954g-hr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-plus-corner" /></template>
