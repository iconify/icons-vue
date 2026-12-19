<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfjeo_b7y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfjeo_b7y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-close" /></template>
