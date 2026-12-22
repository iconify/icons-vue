<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aj05q368w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aj05q368w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-close" /></template>
