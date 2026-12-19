<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrae-rb8p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrae-rb8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:musicnote-bold" /></template>
