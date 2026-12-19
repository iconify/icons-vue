<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f24xe_bwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f24xe_bwt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder" /></template>
