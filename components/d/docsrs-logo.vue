<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wt379xbdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wt379xbdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:docsrs-logo" /></template>
