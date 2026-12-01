<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1us6bvth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n1us6bvth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-xd-filled" /></template>
