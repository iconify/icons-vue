<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxdbk6cca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zxdbk6cca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:route" /></template>
