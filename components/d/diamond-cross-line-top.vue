<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fm2f1lnqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fm2f1lnqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-cross-line-top" /></template>
