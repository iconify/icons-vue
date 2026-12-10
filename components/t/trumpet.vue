<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bt8n9n0-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="bt8n9n0-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trumpet" /></template>
