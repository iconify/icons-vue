<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/je1q6mbnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="je1q6mbnl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cloud-rainbow" /></template>
