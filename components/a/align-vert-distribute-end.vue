<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tku1ztb-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tku1ztb-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-vert-distribute-end" /></template>
