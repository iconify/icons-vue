<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d91zj3mvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d91zj3mvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:printer-2" /></template>
