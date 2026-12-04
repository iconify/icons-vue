<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lmz0k9grr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lmz0k9grr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:grid-lines-vertical" /></template>
