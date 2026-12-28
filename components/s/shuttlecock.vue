<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jiceu7cuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jiceu7cuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:shuttlecock" /></template>
