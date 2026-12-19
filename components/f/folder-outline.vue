<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hy6wjvbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hy6wjvbam"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:folder-outline" /></template>
