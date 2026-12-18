<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj-5chk8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="lj-5chk8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="codicon:debug-breakpoint-conditional" /></template>
