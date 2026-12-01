<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/knc2cvbsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="knc2cvbsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:link-horizontal-off" /></template>
