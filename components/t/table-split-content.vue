<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hgtmzibfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hgtmzibfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-split-content" /></template>
