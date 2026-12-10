<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h4sbs_5rq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="h4sbs_5rq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-user-bold" /></template>
