<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gwe32d0rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gwe32d0rb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-branch-down" /></template>
