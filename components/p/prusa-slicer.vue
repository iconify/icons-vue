<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zwp8u4bnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zwp8u4bnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:prusa-slicer" /></template>
