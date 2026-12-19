<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cs597bbrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cs597bbrv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-left-l" /></template>
