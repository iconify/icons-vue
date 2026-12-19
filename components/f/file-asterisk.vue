<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d59hqjjkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d59hqjjkb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-asterisk" /></template>
