<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ayufw0b-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ayufw0b-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-left-l" /></template>
