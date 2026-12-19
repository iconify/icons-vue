<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aumufybum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aumufybum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-cover-right-dashed" /></template>
