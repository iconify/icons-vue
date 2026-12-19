<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jga53lzuv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jga53lzuv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-bold" /></template>
