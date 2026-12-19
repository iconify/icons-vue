<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d4j7xxqsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d4j7xxqsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-pagination" /></template>
