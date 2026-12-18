<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pnd2rt8_q.css';
import '../../css/b/byb8j8b_s.css';
import '../../css/q/qn7x3zbcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pnd2rt8_q"/><path class="byb8j8b_s"/><path class="qn7x3zbcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-vertical-duo-stroke" /></template>
