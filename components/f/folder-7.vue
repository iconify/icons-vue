<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5a9_kbcv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5a9_kbcv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-7" /></template>
