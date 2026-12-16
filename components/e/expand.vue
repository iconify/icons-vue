<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rcg7t7bpb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rcg7t7bpb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:expand" /></template>
