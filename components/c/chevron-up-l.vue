<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/da8qddb9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="da8qddb9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-l" /></template>
