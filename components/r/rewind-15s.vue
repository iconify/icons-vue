<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gj6fp1_sy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gj6fp1_sy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rewind-15s" /></template>
